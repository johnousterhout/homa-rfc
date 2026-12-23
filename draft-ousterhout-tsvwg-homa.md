---
title: "Homa: An RPC Transport Protocol for Datacenters"
abbrev: "Homa"
category: info

docname: draft-ousterhout-tsvwg-homa-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
workgroup: TSVWG Working Group

author:
 -
    fullname: John Ousterhout
    organization: Stanford University
    email: ouster@cs.stanford.edu
 -
    fullname: Thiyagarajan Velappan
    organization: Mastercard, Inc.
    email: Thiyagarajan.Velappan@mastercard.com
 -
    fullname: Steven Bagby
    organization: Mastercard, Inc.
    email: Steven.Bagby@mastercard.com

normative:
  RFC768:
  RFC9293:

informative:
  RFC791:
  RFC6335:
  RFC6936:
  RFC8085:
  RFC8086:
  RFC8200:
  ReplaceTCP:
    title: "It's Time to Replace TCP in the Datacenter"
    author:
      - name: John Ousterhout
        org: Stanford University
    date: January, 2023
    target:
      https://arxiv.org/abs/2210.00714

  Homa:
    title: "Homa: A Receiver-Driven Low-Latency Transport Protocol Using
           Network Priorities"
    author:
      - name: Benham Montazeri
        org: Stanford University
      - name: Yilong Li
        org: Stanford University
      - name: Mohammad Alizadeh
        org: MIT
      - name: John Ousterhout
        org: Stanford University
    seriesinfo:
      Proc. ACM SIGCOMM 2018, pp. 221–235
    date:
      August 2018
    target:
      https://dl.acm.org/doi/10.1145/3230543.3230564

  HomaLinux:
    title: "A Linux Kernel Implementation of the Homa Transport Protocol"
    author:
      - name: John Ousterhout
        ins: J. Ousterhout
        org: Stanford University
    seriesinfo:
      2021 USENIX Annual Technical Conference (USENIX ATC '21), pp. 773–787
    date:
      July 2021
    target:
      https://www.usenix.org/system/files/atc21-ousterhout.pdf


--- abstract

This document defines the Homa transport protocol. Homa provides
applications with a reliable and efficient mechanism for delivering
request and response messages for remote procedure calls (RPCs).
It is intended for use within datacenters. Homa uses messages,
receiver-issued grants, and packet priorities to support RPC workloads.
Published evaluations report a reduction of more than 10x in tail latency
for short messages relative to TCP for specific workloads
and test conditions; this document does not claim a performance
improvement for all datacenter environments.

--- middle

# Introduction

Homa is a general-purpose transport protocol for use within datacenters.
It is intended for applications that use remote procedure calls (RPCs),
in which a request message is sent from a client to a
server, followed by a response message returned from the server back to the
client. Homa handles the delivery of the messages and also detects
server failures.

Homa differs from TCP [RFC9293] in almost every major aspect of its design:

* Homa implements messages instead of byte streams.

* Homa is connectionless.

* Homa uses receiver-issued grants for flow control and does not depend
  on buffer occupancy as a signal for congestion. These properties
  describe Homa's flow-control mechanism; they do not, by themselves,
  specify congestion control for the switching fabric.

* Homa does not require in-order packet delivery.

These design choices target the latency and message-delivery
requirements of datacenter RPC workloads. Performance depends on the
workload and deployment conditions; this document does not claim that
Homa outperforms TCP in every datacenter environment.

Note: Homa is not suitable for use in WANs or other environments with
high latency. Homa is designed under the assumption of round-trip
times of a few tens of microseconds or less.

This document defines version 1 of Homa.

## Background

TCP has been widely successful, but its byte-stream abstraction and
in-order delivery can add queuing and head-of-line delays for datacenter
RPC workloads, particularly when short messages share the network with
larger transfers. Homa is a clean-slate, message-oriented transport
designed for applications running in datacenters. It uses
receiver-issued grants and packet priorities to address these workload
characteristics. In lab experiments, Homa reduced tail latency for
short messages in mixed workloads at high network utilization by
10-100x compared with TCP [HomaLinux]. These results are specific to
the evaluated workloads and test conditions; they should not be
interpreted as a general performance guarantee across datacenter
deployments.

See [Homa] for more on the rationale for Homa, the original design
of Homa (which differs somewhat from the protocol described here) and
early performance measurements. [HomaLinux] describes the first
implementation of Homa in Linux, with additional performance
measurements.

## Homa Summary

This section contains a brief overview of the key features of Homa. The
features will be discussed in more detail in later sections.

* Homa ensures reliable and flow-controlled delivery of messages for RPCs.
  For each RPC it delivers a request message from the client to the server
  and a response from the server back to the client.

* Homa is connectionless. Alternatively, each RPC can be thought of as
  a lightweight and short-lived connection that lasts until the RPC response
  has been received by the client.

* There is no ordering among Homa RPCs. Each RPC is processed independently,
  so RPCs may not complete in the same order they were initiated.

* Flow control in Homa is driven from receivers, not senders. Short messages
  may be transmitted in their entirety by senders without any flow control.
  Longer messages are divided into an initial *unscheduled* portion followed
  by a *scheduled* portion. The unscheduled portion of the message may be
  transmitted unilaterally by the sender, but the receiver
  controls the transmission of the scheduled portion by sending *grants*.

* Homa prioritizes shorter messages over longer ones. Specifically, it
  attempts to approximate SRPT (Shortest Remaining Processing Time first),
  which gives the highest priority to the messages with the fewest bytes
  remaining to transmit. It does this in several ways:

  * Homa takes advantage of the priority queues in datacenter switches,
    arranging for shorter messages to use higher-priority queues.
    The receiver of a message determines the priority for each incoming
    packet of the message (including unscheduled packets).

  * When a receiver has multiple scheduled messages inbound, the
    receiver uses grants to prioritize shorter messages.

  * When transmit queues build on senders, they use SRPT to prioritize outgoing
    packets. In order to prevent NIC queue buildup, which would damage
    SRPT, Homa endpoints generally need to implement packet pacing.

* The packets for a message may be delivered out of order, and receivers
  MUST reassemble out-of-order messages without requiring
  retransmission. Homa encourages the use of packet spraying for load
  balancing in the switching fabric.

* Homa receivers are responsible for detecting lost packets and
  requesting retransmission.

* Homa implements "at most once semantics" for RPCs. Among other things,
  this means that the server for an RPC must retain its state for that
  RPC until the client has received the response message. Homa implements
  an *acknowledgment* mechanism where clients (eventually) inform servers
  that it is safe for them to reclaim RPC state.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

Commonly used terms in this document are described below (alphabetical
order).

**Acknowledgment:**
: A token sent from an RPC's client to its server, indicating that it
  is safe for the server to delete its state for the RPC. There are no
  packet-level acknowledgments in Homa.

**Client:**
: An entity that initiates a Homa RPC: it sends a request message and
receives the response. This term may refer to either the
application that initiates the RPC or to the corresponding Homa endpoint.

**Common Header:**
: The initial bytes of each packet, which have the same format in all
packets regardless of type.

**Endpoint:**
: An entity that implements the Homa protocol, typically associated with
a single network link on a given machine. Endpoints can act as both
client and server.

**Grant:**
: A token issued by the receiver for a message, which entitles the
  message sender to transmit all of the bytes of the message up to a
  given offset. The grant also specifies the priority to use in
  the message's data packets.

**Homa:**
: The transport protocol described by this document. Homa is a name,
  not an acronym.

**Incoming:**
: Number of bytes of data in a message that have been authorized to be
  transmitted but have not yet been received. Data is authorized if it is
  within the unscheduled portion of a message or if the receiver has
  transmitted a `GRANT` packet for it. Data is considered "incoming"
  even if the sender has not yet received the grant and/or the data has
  not yet been transmitted.

**Maximum Transmission Unit (MTU):**
: The maximum allowable size for a network packet, including all headers.

**Message:**
: The unit of communication that Homa provides to applications.
A message consists of a fixed-length array of bytes ranging in length from a
single byte up to a system-defined upper limit. There are two kinds
of messages in Homa: requests and responses.

**Packet:**
: The unit of transmission between Homa endpoints. Each packet has one
of several types and consists of a type-specific header followed
optionally by part or all of the data for a single message.

**Priority:**
: A value in the range \[0-7\], which is included in transmitted packets
  and used by network switches to select a priority queue at the
  egress port for the packet.
  Switches should be configured to transmit higher-priority packets in
  preference to lower-priority ones.

**Remote Procedure Call (RPC):**
: The primary abstraction implemented by Homa, consisting of a request
message sent from client to server, followed by a response message
returned from the server back to the client.

**Rpcid:**
: An integer that uniquely identifies a given RPC among all of the
RPCs initiated from the same endpoint. The pair <endpoint address, rpcid>
provides a system-wide unique identifier for a Homa RPC. Rpcids are
always even and increase sequentially in order of creation on the
client.

**Scheduled Data:**
: The remainder of a message after the unscheduled data. Transmission
  of scheduled data is controlled by the receiver issuing
  grant packets.

**Server:**
: An entity that receives a Homa request and sends the corresponding
response. This term may refer to either an application program or the
corresponding Homa endpoint.

**SRPT (Shortest Remaining Processing Time):**
: Homa tries to prioritize messages that have the fewest remaining
  bytes to transmit, both on the sender side and the receiver side.

**Top of Rack Switch (TOR):**
: The network switches at the edges of the datacenter switching
  fabric. Individual hosts connect to TORs.

**Unscheduled Data:**
: The initial portion of a message, which may be transmitted
  unilaterally by the sending without waiting for permission
  from the receiver.

# Packet Formats

Homa packets are carried in UDP [RFC768] datagrams over
IPv4 [RFC791] or IPv6 [RFC8200]. The following rules apply to the
UDP encapsulation:

* The UDP destination port MUST be the port assigned to Homa
  (TBD; see {{secIana}}).

* Receivers MUST ignore the UDP source port. Senders MAY use any
  source port value; for example, they may vary it to provide entropy
  for ECMP routing in the switching fabric or for receive-side scaling
  on the receiving host [RFC8085].

* Senders MUST compute the UDP checksum. The zero-checksum mode for
  IPv6 [RFC6936] MUST NOT be used. Receivers MUST discard packets
  with incorrect checksums.

* Homa MUST NOT depend on IP fragmentation. Each Homa packet,
  including its IP and UDP headers, MUST fit within the path MTU, and
  IPv4 packets SHOULD be sent with the Don't Fragment bit set.

The UDP payload consists of a Homa packet as described below (IP and
UDP headers are not shown in the figures).
Each packet has a *type* that determines how the packet is processed.
A packet has two parts:

* A *common header*, which has the same format in all packets,
regardless of type.

* Additional information that is type-specific. Some packet types have
no type-specific information.

All multi-byte fields are transmitted in network byte order
(big-endian). Headers are packed, with no padding or alignment between
fields: the common header is 13 bytes long and type-specific fields
begin immediately after it. The figures for individual packet types
show only the type-specific fields; bit positions in those figures
are relative to the end of the common header.

A packet MAY contain additional bytes after its type-specific header
(for `DATA` packets these bytes contain message data; for other types
they are padding, e.g. to satisfy minimum frame size requirements).
Receivers MUST ignore padding bytes. A receiver MUST discard a packet
that is too short to contain the complete header for its type.

The structure of the common header is specified in {{commonHdr}}.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                             Rpcid (high)                      |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                             Rpcid (low)                     |S|
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |          Source Port          |       Destination Port        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     Type      |
   +-+-+-+-+-+-+-+-+
~~~
{: #commonHdr title="Common header format"}

The fields in the common header are as follows:

**Rpcid:**
: Associates the packet with a particular RPC. If `S` is 1 (the packet
was sent by the server), the Rpcid alone, with the `S` bit cleared,
identifies the RPC at the receiving client. If `S` is 0, the receiving
server identifies the RPC by the combination of the Rpcid and the
source address from the IP header.

**S:**
: If the low-order bit of the Rpcid is 0 it means that the packet was sent
by the client for the RPC; 1 means it was sent by the server.

**Source Port:**
: Homa port number that identifies an application-level entity (such
as a socket) on the machine that sent the packet. Homa port numbers
are independent of UDP port numbers.

**Destination Port:**
: Homa port number that identifies an application-level entity on
the machine that receives the packet.

**Type:**
: Type of this packet. Must have one of the following values:

~~~
     DATA         16
     GRANT        17
     RESEND       18
     RPC_UNKNOWN  19
     BUSY         20
     CUTOFFS      21
     NEED_ACK     23
     ACK          24
~~~

Type value 22 is reserved (the Linux implementation uses it for
debugging). Receivers MUST discard packets with unrecognized types.

## DATA packets {#secDataPkt}

A `DATA` packet contains part or all of the payload for a message. The RPC
for the message is identified in the common header. If the `S` bit is set in
the common header then this packet contains data for the response message
of the RPC; otherwise it contains data for the request. The common header
is followed by the fields shown in {{dataPkt}} and described below.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                             Offset                            |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                         Message Length                        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                           Incoming                            |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                        Ack Rpcid (high)                       |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                        Ack Rpcid (low)                        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |        Ack Server Port        |         Cutoff Version        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |    Retrans    |         Message Data                          |
   +-+-+-+-+-+-+-+-+               .                               |
   |                               .                               |
   |                               .                               |
   |                               .                               |
   |                               .                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
{: #dataPkt title="Type-specific fields of DATA packets"}

**Offset:**
: Offset within the message of the first byte of data contained in
this packet.

**Message Length:**
: The total length of the message in bytes. This MUST be the same in
every data packet for the message.

**Incoming:**
: The total number of initial bytes of the message that the sender
will transmit without receiving additional grants. Includes unscheduled
bytes, granted bytes, plus any additional bytes the sender transmits
unilaterally (e.g. to round up to a full GSO packet).

**Ack Rpcid:**
: Identifies another RPC for which the sender is client and the receiver is
server, whose response message has been fully received by the client.
Indicates that the server can safely reclaim any state for that RPC.
A value of 0 indicates that no RPC is being acknowledged.
See {{secAcks}} below for details on acknowledgments.

**Ack Server Port:**
: The port number (on the server) to which `Ack Rpcid` was sent.

**Cutoff Version:**
: The version number for the priority cutoffs currently used
on the sender for this receiver. See {{secUnsched}} below for details.

**Retrans:**
: If this byte is nonzero it means the packet was sent in response
to a `RESEND` packet.

**Message Data:**
: Partial or complete contents of the message. The amount of data
is determined by the length of the packet. This field is OPTIONAL.

In the simplest case, an RPC requires two `DATA` packets. The first one
contains the entire request; it is transmitted from client to server and
has an `S` bit of zero and a zero `Offset`. The second packet is transmitted
from server to client; it has an `S` bit of one, and a zero `Offset`.

## GRANT packets {#secGrantPkt}

`GRANT` packets are used to manage network queue lengths when multiple
senders attempt to send messages to the same destination. A `GRANT` packet
consists of a common header followed by the fields shown in {{grantPkt}}
and described below.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                             Offset                            |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |    Priority   |
   +-+-+-+-+-+-+-+-+
~~~
{: #grantPkt title="Type-specific fields of GRANT packets"}

**Offset:**
: The recipient of the `GRANT` packet is now entitled to transmit all of the
data in the message given by the `Rpcid` common header field up to (but not
including) this offset.

**Priority:**
: The recipient should use the value of this field as the priority in all
future `DATA` packets transmitted for this message.

## RESEND packets {#secResendPkt}

A Homa endpoint sends `RESEND` packets when message data that it is expecting
to receive is overdue and possibly lost.
A `RESEND` packet consists of a common header followed by the fields
shown in {{resendPkt}} and described below.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                             Offset                            |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                             Length                            |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |    Priority   |
   +-+-+-+-+-+-+-+-+
~~~
{: #resendPkt title="Type-specific fields of RESEND packets"}

**Offset:**
: The offset within the message of the first byte of data to retransmit.

**Length:**
: The number of bytes to retransmit. -1 means that the sender has not
received any data for the message, so the receiver should retransmit
all data that it has previously transmitted.

**Priority:**
: The priority to use for all packets retransmitted in response to
this request.

## RPC_UNKNOWN packets {#secUnknownPkt}

A Homa endpoint sends a packet with type `RPC_UNKNOWN` when it receives a
`RESEND` packet with an Rpcid that is unknown to it (i.e. the endpoint
has no outbound message for that Rpcid). An `RPC_UNKNOWN` packet consists of
a common header with no additional information.

When a client receives an `RPC_UNKNOWN` packet for an RPC whose request
it is still transmitting, it means the server has no record of the RPC
(e.g., all of the request's `DATA` packets were lost), so the client
MUST retransmit all of the request data that it has previously sent.
When a server receives an `RPC_UNKNOWN` packet, it means the client no
longer has any record of the RPC (e.g., the client aborted it), so the
server SHOULD discard its state for the RPC.

## BUSY packets {#secBusyPkt}

Packets with type `BUSY` are sent by an endpoint when it is unable or
unwilling to perform an action expected by the receiving endpoint.  A `BUSY`
packet indicates that the sending endpoint is alive and well and will
eventually get around to the expected action, so the receiver
should not time out the RPC.
`BUSY` packets are issued in the following situations:

* When the server for an RPC receives a `RESEND` request for the response
  message, but the response message is not yet available.

* When an endpoint receives a `RESEND` request for message data that is
  available, but it has chosen not to transmit the data because of its
  SRPT policy.

* When the client for an RPC is withholding grants for the response message
  in order to prioritize other messages; if it doesn't send occasional
  `BUSY` packets the server will time out the RPC.

A `BUSY` packet consists entirely of the common header.

## CUTOFFS packets {#secCutoffsPkt}

Packets with type `CUTOFFS` specify how the recipient should
assign priorities for unscheduled packets in the future
(see {{secUnsched}} for details).
A `CUTOFFS` packet consists of a common header followed by the fields
shown in {{cutoffsPkt}} and described below.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                           Cutoffs[0]                          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                           Cutoffs[1]                          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                              ...                              |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                           Cutoffs[7]                          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |         Cutoff Version        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
{: #cutoffsPkt title="Type-specific fields of CUTOFFS packets"}

**Cutoffs:**
: An array of 8 monotonically nonincreasing 32-bit values. The priority for an
unscheduled `DATA` packet sent from the `CUTOFFS` recipient to its sender
MUST be the largest `i` such that `Cutoffs[i]` is greater than or
equal to the length
of the packet's message. Entry 0 in `Cutoffs` must be greater than or
equal to the largest allowable message length.

**Cutoff Version:**
: Identifies this particular choice of cutoffs; the `CUTOFFS` recipient
MUST include this value as the `Cutoff Version` in all
future `DATA` packets sent to the `CUTOFFS` sender (this allows the sender to
detect when cutoffs need to be updated).

## NEED_ACK packets {#secNeedAckPkt}

A `NEED_ACK` packet is sent from the server for an RPC to the client.
It indicates that the server has transmitted all of the data in the
response message for an RPC and would like to reclaim its state for
that RPC. However, it cannot do so until the client has acknowledged
receiving the entire response. If the client is no longer waiting for
the indicated `Rpcid` (or if the `Rpcid` is unknown), it MUST respond with
an `ACK` packet that includes the `Rpcid`. If the client has not yet
received the full response, it need not respond to the `NEED_ACK` packet
(but it SHOULD issue a `RESEND` for any unreceived bytes).

The structure of a `NEED_ACK` packet consists of a common header with
no additional information.

## ACK packets {#secAckPkt}

An `ACK` packet is sent from a client to a server.  It acknowledges that
the server can safely reclaim state for one or more RPCs.
An `ACK` packet consists of a common header followed by the fields
shown in {{ackPkt}} and described below.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |            Num_Acks           |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   .                                                               .
   .        Ack Entries (5 entries, 10 bytes each, unpadded)       .
   .                                                               .
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
{: #ackPkt title="Type-specific fields of ACK packets"}

An `ACK` packet can acknowledge multiple RPCs. First, it acknowledges the
RPC identified by the `Rpcid` and `Destination Port` fields of the common
header (the `Destination Port` is the server's port for the RPC).
It also acknowledges additional RPCs specified by the fields below.

**Num_Acks:**
: The number of valid entries in the array of acknowledgments that
follows this field. Must be no greater than 5.

**Ack Entries:**
: An array of 5 ack entries, which immediately follows `Num_Acks` with no
padding. The array always contains 5 entries, regardless of the value of
`Num_Acks`, so an `ACK` packet is always 65 bytes long. Receivers MUST
ignore entries beyond `Num_Acks`.

Each ack entry is 10 bytes long, with the format given in {{ackEntry}}
(bit positions are relative to the start of the entry):

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                        Ack Rpcid (high)                       |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                        Ack Rpcid (low)                        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |          Server Port          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
{: #ackEntry title="Format of an ack entry"}

The fields of each entry are as follows:

**Ack Rpcid:**
: Identifies an RPC with the following properties:

    * The source of the `ACK` packet was the client for the RPC and the
    target of the `ACK` packet was its server.

    * The RPC's response message has been fully received by the client.

    * Or, the `Ack Rpcid` was received in a `NEED_ACK` message but was unknown
    to the client.

**Server Port:**
: The server port associated with `Ack Rpcid`.

*It does not appear that acks need to include a `Server Port`. This field
should probably be eliminated (in both `ACK` and `DATA` packets).*

# Policy Considerations for Grants {#secGrants}

The policy for issuing grants (which messages to grant at any given time and
how much to grant to each message) involves complex considerations and has
a significant impact on message latency and throughput, network link
utilization, buffer occupancy in network switches, and packet drops.

The basic lifecycle of a message requiring grants is as follows:

* The message sender transmits one or more packets containing unscheduled
  data. It is possible for the amount of unscheduled data in a message to
  be zero; in this case the sender transmits a `DATA` packet containing
  no data (but it will indicate the message length).

* Once the first `DATA` packet has been received, the receiver begins
  issuing grants for the scheduled bytes of the message.

* As grants arrive at the sender, it transmits additional `DATA` packets. As
  these packets are received, the receiver issues additional grants, until
  eventually the entire message has been transmitted.

## Achieving high throughput

At any given time there is a range of bytes in a message that have been
granted but not yet been received. The number of bytes in this range is
referred to as the *incoming* for the message. A byte is considered to
have been granted once the `GRANT` packet has been transmitted by the
receiver,  even if the grant has not yet been received by the sender and/or
the packet containing the byte has not been transmitted by the sender.
Unscheduled data has been implicitly granted, so it is included in the
message's incoming as soon as the first `DATA` packet arrives at the receiver.

The term *total incoming* refers to the sum of the incomings of all messages
known to an endpoint.

In order for a message to achieve the full throughput of the network, its
incoming must always be at least as large as the bandwidth-delay product (BDP)
for a packet roundtrip. The relevant bandwidth for BDP
is that of the network links connecting hosts and top-of-rack switches
(TORs); this discussion assumes for simplicity that all host-TOR uplinks
have the same bandwidth. The delay for BDP must include all software
overheads in addition to delays in the network hardware.
For example, delay can be measured on the sender as the time
from when the first `DATA` packet for a message is passed to the NIC until
the packet
has been received and processed by software on the receiver, a `GRANT`
packet is issued by the receiver, the `GRANT` is received and processed
by software on the sender, and a subsequent `DATA` packet has been
passed to the NIC. On the receiver, delay can be measured as the time
from when Homa software receives a `DATA` packet until a new `GRANT`
has been transmitted, the `GRANT` has been received and processed by
software on the sender, a `DATA` packet  authorized by the `GRANT`
has been transmitted, and that packet has been received by Homa software
on the receiver.

The round-trip time for BDP is dominated by software overheads.  For example,
the network hardware contribution to round-trip time can be as low as 5 μs,
but the total round-trip time including software is likely to be at least
15-20 μs in the best case on unloaded servers [HomaLinux]. Software overheads
are affected significantly by server load (e.g., hot spots can cause large
delays in servicing incoming packets). On servers
with moderate loads, median round-trip times are likely to be at least
30-50 μs, with 99th-percentile times of 100-300 μs [HomaLinux].
If we assume a round-trip time of 100 μs in order to ensure consistently
high throughput under load, with a link speed of 100 Gbps, then the
incoming for a message (and also the amount of unscheduled data) must
be at least 1.25 Mbytes. As discussed below, buffer occupancy
considerations may make this amount impractical.

## SRPT and Overcommitment

Grants play an important role in implementing SRPT. If a receiver has
multiple inbound messages, it MUST use grants to prioritize messages
with the fewest remaining bytes to transmit.

One simple approach is to issue grants only to the single highest priority
message, allowing that message to consume the entire downlink bandwidth. Then,
once the highest priority message is completely granted, the receiver can
issue grants to the next higher priority message, and so on. If a new
message begins arriving and has fewer remaining bytes than the current
highest priority message, then the receiver stops granting to the previous
message and begins granting to the new message.

Unfortunately a one-message-at-a-time approach will result in wasted
link bandwidth. The problem is that a sender may also have multiple
outbound messages. If it has grants for more than one of them, then it
will dedicate its uplink bandwidth to the highest priority message.
Thus, when a receiver issues a grant it cannot be certain that the
sender will transmit the granted bytes immediately. If a receiver
only grants to one message and that message's sender chooses not to
transmit the message, then there will be a "bubble" on
the receiver's downlink where its bandwidth is not utilized, even
though there might be other inbound messages that could use the bandwidth.
Measurements in [Homa] indicate that a one-message-at-a-time approach
wastes about 40% of the link bandwidth in mixed workloads.

In order to maximize link bandwidth utilization, receivers SHOULD
*overcommit* their downlinks; that is, they should maintain outstanding
grants for more than one message at a time. With this approach, even if
some senders choose not to transmit, other senders can use the available
link bandwidth. A degree of overcommitment of 4-8 seems adequate in practice.

Overcommitment has two potential negative consequences. The first is that
it potentially weakens SRPT: if the highest-priority sender is willing to
transmit, there may be packets from lower-priority messages that compete
for the downlink bandwidth, thereby reducing the throughput for the
high-priority message. This problem is solved by using priorities, as
discussed in {{secPriorities}}.

The second problem with overcommitment is that it increases buffer
occupancy in the network switch. If a receiver grants to multiple inbound
messages and all of their senders transmit, the aggregate bandwidth of
transmission will exceed the bandwidth of the receiver's downlink, so
packets will be buffered at the egress port in the TOR. The amount of
buffer space occupied will equal the total incoming across all of the
receiver's inbound messages, less one BDP. Thus, the
more messages a receiver grants to, the more buffer space will be
consumed in the TOR (assuming total incoming increases with the degree
of overcommitment). Buffer management is discussed in {{secBuffers}}.

## One message per endpoint

Under normal conditions, a Homa endpoint SHOULD only issue grants to a
single message from a given endpoint. If a receiver grants to multiple
messages from the same endpoint, the sender will only transmit the higher
priority of the two messages; if the sender has some other message to a
different destination that is even higher priority, then it will not
transmit either of the two lower-priority messages. Thus there is no
point in granting to a second message from the same endpoint; better to
use that grant for a message from a different endpoint, even if it is
lower priority.

However, as network speeds increase it may make sense for a receiver
to grant to multiple messages from the same endpoint. This is because
it is becoming increasingly difficult for a single message to consume
all of the outbound bandwidth of a network link. For example, the
bandwidth for copying data from user space into network packets
has been measured at 30-40 Gbps on some machines; this is inadequate
to support a 100 Gbps link. When this occurs, it may make sense to
grant to multiple messages from the same endpoint in order to ensure
full usage of the sender's uplink.

## FIFO grants

The SRPT policy has been shown to result in low latencies across almost
all message lengths {{Homa}} {{HomaLinux}}. Although the latency benefits are
greatest for short messages, Homa also reduces latencies for
long messages when compared to the "fair sharing" approach used in TCP.
This is because SRPT results in "run to completion" behavior. Once a
message becomes highest priority, it will remain highest priority until
it completes (unless a new message with higher priority arrives) so it
will finish quickly.  In contrast, fair sharing will split the available
network bandwidth across all of the inbound messages, so all of the
inbound messages finish slowly. This is similar to a phenomenon
observed in process scheduling: when there are many CPU-bound processes,
FIFO scheduling results in lower average completion time than round-robin.

In principle it is possible that SRPT could result in starvation for the
longest inbound message, if there are enough shorter messages to fully
utilize the link bandwidth. This is unlikely to occur in practice, though,
since network links are rarely driven at 100% capacity; lab experiments
have found it difficult to generate starvation even with adversarial
workloads.

To eliminate any possibility of starvation, a receiver MAY reserve a
small fraction of its link bandwidth for grants to the oldest inbound
message rather than the highest priority one.  A FIFO fraction of about
5% seems adequate to eliminate starvation even under pathological
conditions.

# Priorities and Cutoffs {#secPriorities}

Homa uses the priority queues in modern data center switches to implement
SRPT. A sender can specify a priority in each outbound packet (for example,
using the high-order bits of the DSCP field in IPv4 or the high-order bits
of the Traffic Class field in IPv6).
Network switches can be configured to use the priority value in a packet
to place the packet in one of several queues at the switch egress port.
Switches can also be configured to serve the egress queues in strict
priority order, so that higher-priority packets are transmitted before
lower-priority packets. This section describes how Homa uses packet
priorities.

## Scheduled packets

Each `GRANT` packet contains a Priority field, which the sender MUST use
for all subsequent packets in the associated message until the next
`GRANT` is received. The receiver thus
has direct control over the priority for each scheduled packet. When a
receiver grants to multiple inbound messages at once, it SHOULD assign
a different priority for each message (highest priority for the message
with the fewest remaining bytes to transmit). This ensures that when
multiple senders transmit simultaneously and the receiver's TOR link
is overcommitted, packets from the highest priority message will be
transmitted and packets for other messages will be queued in the TOR.
If the highest-priority sender chooses not to transmit its message,
then packets from other messages will get through to the receiver.
The use of priorities allows Homa to achieve "perfect" SRPT even when
overcommitting its TOR link.

## Unscheduled packets {#secUnsched}

For unscheduled packets the receiver must assign packet priorities in
advance. It does this by analyzing recent incoming traffic and
assigning unscheduled priorities based on message length (shorter messages
receive higher priorities). A collection of "cutoffs" identifies the
message lengths that separate different priority
levels. Each receiver communicates its cutoffs to senders using `CUTOFFS`
packets. Senders retain information about the cutoffs for each
endpoint that they communicate with, and use that information to choose
priorities for unscheduled packets.

A version number is associated with the cutoff information for each
endpoint. A receiver SHOULD occasionally update its cutoffs to reflect
changes in traffic patterns and when it does so it MUST assign a new
version number for the new cutoffs.  The version number is included in
`CUTOFFS` packets, saved on senders, and included in `DATA`
packets from the sender to the corresponding receiver. When `DATA`
packets arrive with out-of-date Cutoff Versions, the receiver MUST
occasionally send new `CUTOFFS` packets to update the sender. It is
not necessary or desirable to send `CUTOFFS` packets for every out-of-date
`DATA` packet, since this would result in redundant `CUTOFFS` updates.
At the same time, `CUTOFFS` packets could be lost, so it may be
necessary to resend `CUTOFFS` packets if `DATA` packets continue to
arrive with out-of-date Cutoff Versions.

Homa endpoints SHOULD assign unscheduled priorities so that each
priority level is used for about the same number of incoming bytes.
First, an endpoint can use recent traffic statistics to compute the
total fraction of incoming bytes that are unscheduled. The available
priority levels SHOULD be divided between unscheduled packets and
scheduled packets using this fraction; e.g., if 75% of incoming bytes
are unscheduled, then 75% of available priority levels SHOULD be used
for unscheduled packets and 25% of available priority levels SHOULD be
used for scheduled packets. The highest priority levels MUST be
assigned to unscheduled packets. At least one priority level MUST be
available for each of unscheduled and scheduled packets, but the
lowest unscheduled priority level MAY also be used as the highest
scheduled priority level.

Once the number of unscheduled priority levels is known, the cutoffs
between unscheduled priorities SHOULD be chosen so that each priority
level is used for the same amount of traffic (based on recent traffic
patterns). Higher priority levels go to shorter messages.

## How many priority levels?

Measurements suggest that 4 priority levels is enough to produce
good performance and additional priority levels beyond 4
provide little benefit [HomaLinux]. Homa can operate with a single
priority level and still provide better latency than
TCP, though additional priority levels provide significant latency
improvements.

## Priorities and overcommitment

The number of priority levels assigned for scheduled packets need
not be the same as the degree of overcommitment. Suppose that an
endpoint is currently granting to M inbound messages and there
are S scheduled
priority levels. If M > S, then the S-1 highest priority messages
SHOULD each use a dedicated priority level and the M-(S-1) lowest
priority messages SHOULD share the lowest scheduled priority level.
If M < S, then the M lowest scheduled priorities SHOULD be used for
grants (reserving the highest priority levels allows faster
preemption if new higher-priority messages arrive).

## Control packets

All packets other than `DATA` packets SHOULD use the highest available
priority level in order to minimize the delays experienced by these
packets. It is particularly important for `GRANT` packets to have high
priority in order to minimize control lag and maximize throughput.

## Priorities and the switching fabric

Packet priorities are most useful at the egress ports of TOR switches,
since this is where congestion is most likely to occur. It is unclear
whether there is any benefit to using priorities for other egress ports
within the switching fabric. Congestion is less likely to occur at these
ports (see {{secBuffers}} for discussion) and the priorities computed by Homa may
not make much sense within the switching fabric (the priorities for each
receiver are computed independently, and the packets at an egress port
within the fabric could represent a variety of receivers, so it doesn't
make sense to compare their priorities).

# Retransmission and Timeouts {#secRetrans}

Homa uses unreliable datagram protocols for packet delivery, so it
must be prepared to retransmit lost packets. In Homa, retransmission of
message data is requested explicitly by the receiver of the message,
using `RESEND` packets as described in {{secResendPkt}}.

## When to issue RESENDs

`RESEND` packets are triggered by lack of progress in a message.
Specifically, if a period of time elapses without the arrival
of an expected data packet, then the receiver for the message
issues a `RESEND`
packet for the missing data. Ultimate responsibility for `RESEND`s
lies with the client: if it has not received the entire response
message within an expected time then it MUST issue `RESEND` request(s)
for the missing part(s) of the response. The client MUST issue
`RESEND`s for the response even if the request message has not been
fully transmitted, for reasons given in the next paragraph.

Servers MUST issue `RESEND`s for missing parts of the request message;
these MAY
be triggered in either of two ways. First, the server MAY set its own timers
to track progress on request messages and then issue `RESEND`s if
packets do not arrive in a timely fashion. However, these timers are
not sufficient because all of the packets of the request message may be
lost. If this happens the server will have no knowledge of the RPC and
cannot issue `RESEND`s. However, the client will eventually
send a `RESEND` for the response. If a `RESEND` arrives at a server
for an unknown RPC, then the server MUST issue an `RPC_UNKNOWN` packet.
On receipt of the `RPC_UNKNOWN`, the client retransmits everything
it has previously sent. A server MAY choose not to set its own
timers and to rely entirely on `RESEND` requests sent by clients.

Choosing the *resend interval* (how long to wait for expected data before
issuing `RESEND`s) involves a tradeoff among several considerations:

* If a packet has been lost, it is desirable to issue the `RESEND` as
  quickly as possible; long resend intervals introduce unnecessary
  delays.

* Short resend intervals create unnecessary overheads if packets are
  delayed but not actually lost. For example, on Linux
  servers as of December 2025, packets occasionally experience
  software processing delays of 5ms or more on the receiving host.

* `RESEND`s will occur when the service time for an RPC is longer than
  the resend interval. These `RESEND`s are unnecessary and waste resources,
  so the resend interval should be large enough to cover most service
  times.

In the Linux kernel implementation of Homa, the resend interval is
currently 5 ms.

## Avoiding unnecessary RESENDs

There are some situations where `DATA` packets for a message do not arrive,
but the receiver can determine from its own state that it should not expect
those packets to arrive until it takes additional steps. In such situations
endpoints SHOULD NOT send extraneous `RESEND`s. Here are a few examples:

* If all granted bytes have been received, then a receiver should not issue
  `RESEND`s for bytes that have not yet been granted.

* If a client has not yet transmitted all of the granted (or unscheduled)
  bytes for a request message, it should not issue a `RESEND` for the response.

## Responding to RESENDs

When an endpoint receives a `RESEND` packet it MUST respond in order to prevent
timeouts at the packet's sender. It MAY respond in either of three ways:

* The endpoint receiving the `RESEND` MAY retransmit the range of bytes
  requested in the `RESEND` packet (it MUST set the `Retrans` flag in each
  retransmitted DATA packet).

* The endpoint receiving the `RESEND` MAY respond with `RPC_UNKNOWN`. This
  happens if the receiver of the `RESEND` has no record of the RPC: either
  it is the server for the RPC and has not yet received any `DATA` packets
  for the request, or it is the client and the RPC no longer exists.

* The endpoint receiving the `RESEND` MAY respond with a `BUSY` packet. This
  indicates that the recipient of the `RESEND` is alive and aware of the message but is not
  yet prepared to transmit the requested data. This can happen if a server
  receives a `RESEND` for an RPC's response at a time when it has received
  the entire request but the RPC is still being serviced so the response
  message is not yet ready. This can also happen if the endpoint receiving
  the `RESEND` has chosen not to transmit the "missing" data (e.g., it is
  using all of its uplink bandwidth for higher priority transmissions).

`GRANT` packets can also be lost. A receiver expects all granted data to
arrive, even if the sender may not have received the grant, so it will
eventually issue a `RESEND` for granted data that has not arrived. If an
endpoint receives a `RESEND` for data beyond the range it has been
granted, it MUST assume that a `GRANT` packet was lost and treat the
`RESEND` as a grant for the requested range, in addition to responding
to the `RESEND` as described above.

## Timeouts

If an endpoint issues multiple `RESEND` packets for an RPC and receives no
response from the peer endpoint, the peer is considered to have failed.
When this happens, all RPCs involving that endpoint SHOULD be aborted.

An endpoint that has transmitted all of the granted bytes of an outgoing
message and is waiting for more grants does not issue `RESEND`s for that
message, so it needs a different way to detect peer failures. A server
in this situation SHOULD discard its state for the RPC if no packets
arrive from the client for the RPC during an extended period. To prevent
this, a client that is withholding grants for a response MUST send
occasional `BUSY` packets to the server (see {{secBusyPkt}}). A client
waiting for grants for a request needs no special mechanism: it issues
`RESEND`s for the response, to which the server responds with `BUSY`
packets.

An endpoint SHOULD NOT delete per-peer state for a timed-out endpoint,
such as unscheduled priority cutoffs. This is because the peer might
not have actually crashed. It is possible that the timeout occurred
because of a disruption in communication, but the peer is still alive
and will eventually resume communication.

An endpoint SHOULD NOT timeout a peer until multiple `RESEND` packets
have been issued with no response. This is because any given `RESEND`
packet could potentially be lost. Timeouts are expected to be infrequent
and the consequences of a timeout are relatively severe, so it is
better to wait long enough to be certain that the peer has
crashed or is unreachable.

# At-Most-Once Semantics {#secAcks}

While a server retains state for an RPC, it MUST NOT pass that request
to the server application more than once. This duplicate-suppression
property does not guarantee at-most-once execution after the server
reclaims the RPC state, crashes, or restarts. In those cases, a delayed
or retried request can be treated as a new RPC and can be executed
again. Applications that require at-most-once effects across state
reclamation, crashes, or retries need application-level deduplication
that persists across those events.

Duplicate suppression requires careful management of RPC state on
servers. The server creates internal state for an RPC
when it receives the first `DATA` packet for that RPC. Under normal
conditions the state will be retained until the RPC has been executed
by the application and the result has been returned to the client.

Up until the request message is passed to the server application for
execution, the server MAY delete its state for the RPC. Once the
request message has been passed to the server application, the server
endpoint MUST retain its state
for the RPC until the client has received the response message or
the server has reason to believe the client has crashed.
If a server deletes its state before one of these events occurs, a
`RESEND` from the client could cause the creation of a new RPC on the
server. Applications requiring duplicate suppression beyond the
lifetime of this endpoint state need a separate, durable mechanism.

Homa includes an acknowledgment mechanism that clients use to notify
servers that they have received the full response for an RPC; this
indicates to the server that it can safely delete its state for the
RPC. Acknowledgments MAY be made in either of two different ways:

* The acknowledgment for an RPC MAY be piggybacked on a future `DATA`
  packet sent by the client. Each `DATA` packet includes space in its header
  to acknowledge one RPC.

* A client MAY send an explicit `ACK` packet, which may contain multiple
  acknowledgments.  This form may be useful if a client has RPCs to
  acknowledge but no new RPCs to use for piggybacking acknowledgments.
  `ACK`s are also sent in response to `NEED_ACK` packets, as discussed
  below.

Acknowledgments are not reliable. Both `DATA` and `ACK` packets may be lost,
and there is no way for a client to know whether an acknowledgment has been
received by the server. Although clients SHOULD attempt to acknowledge
each completed RPC, they MAY delete information about a pending
acknowledgment once it has been included in a `DATA` or `ACK` packet.

If a server fails to receive an acknowledgment within a reasonable
time after sending the last `DATA` packet for a response message,
then it MUST request an acknowledgment for the RPC using a `NEED_ACK`
packet. When a client receives a `NEED_ACK` packet, it MUST return
an `ACK` packet unless it can determine that it has not received
the RPC's response. A client must return an `ACK` if it has no
state for the RPC (this is likely to be the case, since the client
can delete its state for an RPC once it has received the response).

If a client receives a `NEED_ACK` packet for an RPC with an incomplete
response, it MUST NOT return an `ACK` packet. However, it
MAY issue `RESEND` requests for missing packets at this time.

`NEED_ACK` packets are not reliable, so servers MUST continue to issue
`NEED_ACK` requests for an RPC until an acknowledgment has been received.
 If an extended period of time elapses with no communication of any
 sort from the peer endpoint for the RPC, then the server MAY assume
 that the client has crashed and reclaim its state for the RPC.

An extended disruption of communication can cause the server to assume
a client crash and delete its state for the RPC. The timeout period on
the server MUST be long enough so that even if the client has not
actually crashed it will have timed out the RPC on its end and aborted
it.

## Discussion

The duplicate-suppression property above does not prevent a delayed
request from being executed again after the server has deleted its RPC
state. Preventing this requires additional state to detect old requests,
such as a per-client high-water mark of processed RPC identifiers.
This document does not specify such a mechanism.

It is questionable whether at-most-once semantics are worth the complexity
they add to the protocol. Applications generally expect it, so not
attempting to provide it could discourage Homa adoption.
However, applications are likely to retry operations after
server crashes, which can lead to multiple executions. Thus, the
only truly safe approach is for duplicate executions to be detected and
discarded at application level. This isn't a problem that can be solved
entirely by network transport.

# Pacing {#secPacer}

Homa endpoints MUST implement an SRPT policy for packet transmission,
where packets from short messages are given priority for transmission
over those from long messages. However, few if any NICs  support a notion
of transmit priority: packets will be transmitted (roughly) in the order
in which they were enqueued at the NIC. If a long queue of transmit packets
builds up in the NIC, then a new packet for a short
message will suffer head-of-line blocking in the NIC transmit queue.
Homa endpoints MUST attempt to reduce head-of-line blocking delays in
the NIC for short messages.

To prevent head-of-line blocking delays in NICs that do not support
priorities, Homa endpoints MUST limit the buildup of transmit queues
in the NIC. One way to do this is with a *pacer*, which throttles the
rate at which packets are enqueued in the NIC so that it doesn't exceed
the link speed.  If a large number of outbound packets arrive suddenly,
most of them will be queued in the pacer, not in the NIC.  The pacer
queue can be managed with SRPT so that short messages are not
delayed by long ones.

Here are some considerations for the design of the pacing mechanism:

* The timing of a software pacing mechanism is not perfectly predictable
  (e.g., the pacer could be delayed by interrupts)
  so the pacer must allow a small queue in the NIC in
  order to keep the uplink fully utilized if the pacer is momentarily
  non-responsive. In the Linux kernel implementation, 5 μs worth of data seems
  to be adequate.

* The pacing mechanism must include all outbound network traffic,
  including packets from TCP and other non-Homa protocols. Otherwise
  non-Homa traffic can generate long NIC queues, which will degrade
  Homa performance.

* The pacer should limit output to just slightly less than the network
  bandwidth in order to be safe. If it errs and generates output at
  a rate even slightly higher than the network bandwidth, long queues
  will build up in the NIC during bursts of high load.

* Unfortunately, NICs cannot always transmit packets at full link speed;
  for example, measurements of 100 Gbps Intel NICs in December 2025 showed
  NIC output as low as 80% of link bandwidth even with a large backlog of
  (mixed-size) output packets. As a result, with this approach alone NIC
  queues frequently build up (measurements showed total NIC backlogs of
  5 MB or more under high network load). If the pacing rate is reduced to
  a level where the NIC can always keep up, it would sacrifice link bandwidth
  in the normal case where the NIC can transmit at line rate.

* Thus the Linux kernel implementation of Homa also uses a second approach,
  which is based on information maintained by the Linux dynamic queue limits
  mechanism (DQL). DQL keeps counters that indicate how many bytes of
  packet data are in the NIC's possession (i.e. packets that have been passed
  to the NIC but not yet returned after transmission). If the number of
  outstanding bytes exceeds a limit then the NIC is considered congested and
  Homa will stop queuing more packets until the congestion subsides.
  Measurements in January 2026 indicate that this reduces worst-case total
  NIC queuing by 2-3x.

* It might seem that the second approach is sufficient by itself, so the
  first approach is not needed. Unfortunately there can be a significant lag
  (10's of μsecs) between when a packet is transmitted and when the DQL
  counters get updated. In order to keep the NIC running at line rate,
  The NIC must be allowed to buffer enough data to cover that lag (40 μsecs as
  of May 2026); this means that outgoing packets can be queued for as much
  as 40 μsecs. In contrast, the rate-based pacing mechanism can limit
  NIC buffers to about 5 μsecs, which provides a much tighter bound on NIC
  queue length. Thus, tail latency for short messages is minimized with a
  dual approach: the time-based pacing mechanism keeps the NIC queue very
  short in the normal case where the NIC can transmit at full link speed,
  and the DQL-based mechanism limits queue buildup in situations where the
  NIC can't transmit at full link speed. Measurements in May 2026 indicate
  that disabling either of these techniques increases P99 latency for
  short messages by 10-15%.

* It may make sense for the shortest packets to bypass the pacing mechanism
  completely (transmit them immediately without checking for NIC congestion).
  This is done in the Linux kernel implementation because (a)  it reduces tail
  latency significantly for short packets, (b) modern machines cannot
  generate enough short packets to cause NIC queue buildup, and (c) the
  the mechanism for transmitting deferred packets is implemented in a single
  thread, which doesn't have enough throughput to handle all the short
  packets at high load (whereas the normal processing for packets that are
  not deferred happens concurrently on multiple cores).

When implementing an SRPT policy for packet transmission, Homa
endpoints MAY choose to reserve a small amount of outbound
bandwidth for the oldest message in order to prevent starvation.
The motivation for this is similar to the FIFO granting mechanism
described in {{secGrants}}.

# Managing Buffer Occupancy in Switches {#secBuffers}

Homa's performance will degrade badly if packets are dropped frequently
because of buffer overflows in the network switches (occasional packet
drops are not problematic). Homa does not depend on packet drops for a
congestion signal, so in principle there should be no packet drops.
However, modern switches have limited buffer space and the amount of
switch buffer memory is not increasing as quickly as network bandwidth.
This increases the likelihood that switch buffers will overflow.

## Sources of buffer buildup

The most common location for buffer buildup is at the edge downlinks from
TORs to hosts. Queuing is caused by incast,
where multiple senders transmit simultaneously to the same receiver.
Assuming all links have the same bandwidth, there is no way for the
receiver's downlink to transmit packets as fast as they arrive
at the TOR.

Homa gives receivers considerable control over their incoming
traffic, and thus over buffer buildup. However, queuing at TOR
downlinks can still happen in 2 ways:

* Unscheduled messages. Senders can transmit the initial bytes of messages
  without receiving permission in advance from receivers. This feature
  provides a significant latency benefit, but it carries the risk of
  buffer buildup. There is no limit to how many senders
  can transmit unscheduled packets to the same receiver at once.

* Overcommitment. Receivers intentionally issue grants to multiple
  incoming messages at once; this will result in
  buffer buildup in the switch. The buffer buildup from granted packets
  is limited by the degree of overcommitment: as discussed previously
  in {{secGrants}}, the
  worst-case packet queuing in the switch from grants will be equal to the
  receiver's total incoming data, minus one BDP.

Both forms of queuing can happen simultaneously.

Buffer buildup can also occur within the switching fabric, for example
if multiple long messages are routed across the same internal link in
the fabric.

## Configuring the network

Network switches SHOULD be configured in 2 ways to reduce the likelihood of
buffer overflows for Homa:

* Buffer space within a switch SHOULD be shared dynamically across
  egress ports, rather than statically allocating
  space to each port. This is particularly important for the TOR
  downlinks: when incast occurs at one port, there will be other
  ports that are underutilized. It is unlikely that there will be large
  queues on many egress ports simultaneously.

* Packet spraying SHOULD be used for Homa packets within the switching
  fabric (i.e.  different packets within a message may take different
  paths through the fabric in order to balance loading within the fabric).
  In contrast, TCP requires flow-consistent routing: packet reorderings
  cause problems for TCP, so all of the packets within a TCP flow must
  follow the same path through the fabric to prevent reorderings.
  With flow-consistent routing, queues can build up in the fabric if
  two flows happen to share an internal link within the fabric; this
  can occur even if the fabric overall is underutilized. With
  packet spraying, queues are unlikely to form in the fabric unless
  the entire fabric is running at near-capacity (and modern datacenters
  are generally configured with excess fabric capacity).

## Dealing with inadequate buffer space

Depending on the workload, the network speed, and the available switch
buffer space, it is possible that packet drops may occur for Homa
at an unacceptably high level. If this happens, Homa can be modified
in two ways to reduce its buffer utilization.

* Reduce the amount of unscheduled data allowed for each message.
  Ideally, the amount of unscheduled data should equal the BDP:
  this allows messages to be transmitted at full network bandwidth
  when the network is underloaded. Reducing the amount of unscheduled data
  will introduce a small delay for messages that require grants
  (e.g., if the unscheduled data limit is reduced to 0.6 BDP, then
  messages needing grants will incur an extra delay of 0.4 RTT)
  but it will also reduce buffer usage during incast of unscheduled
  packets.

* Use grants to limit the total amount of incoming data. To do this,
  Homa endpoints SHOULD keep track of their total incoming data,
  including both unscheduled and scheduled data.
  An adjustable limit SHOULD be supported, such that grants will not
  be issued when total incoming data exceeds the limit. As the limit
  is reduced, Homa endpoints SHOULD either reduce the degree of
  overcommitment or reduce the amount of incoming for each message
  below one BDP.  Each of these reductions will have some impact
  on throughput, but this impact is likely to be less damaging
  than the impact of frequent packet drops.

# Acknowledgments

TBD

# Security Considerations

This area is currently almost completely unaddressed in Homa. We would
welcome help identifying potential threats and other security issues.

Homa relies on UDP encapsulation, which provides no authentication or
confidentiality. Any host that can send UDP packets to a Homa endpoint
can inject Homa packets, so Homa is intended for use only within
datacenter networks where such access is controlled. Because Homa
uses a fixed UDP destination port, firewalls and other network devices
can easily identify and filter Homa traffic (e.g., to keep it from
entering or leaving the datacenter).

# IANA Considerations {#secIana}

IANA is requested to assign a UDP port number for Homa from the User
Ports range of the "Service Name and Transport Protocol Port Number
Registry" [RFC6335], with the following registration:

Service Name:
: homa

Transport Protocol:
: udp

Assignee:
: IESG <iesg@ietf.org>

Contact:
: IETF Chair <chair@ietf.org>

Description:
: Homa transport protocol

Reference:
: This document

Homa uses this port as the UDP destination port in all Homa packets.

# Questions and Unresolved Issues

The following questions are included to invite feedback from interested parties. Their resolution may require further
discussion before this document can serve as a complete interoperable
protocol specification.

## Requirement language, policy, and implementation guidance

* How to decide whether to use MUST vs. SHOULD? E.g., if something
  only affects performance but not correctness, is that a SHOULD?

* To what degree should this document discuss policy choices, vs. just
  the mechanisms? In some cases, such as policies for issuing grants,
  it's not a problem if different endpoints use different policies.
  To what degree should that be reflected here?

* How much should this document reflect current hardware and software
  characteristics?

* Should this document describe details of the Linux implementation?
  This information might be useful to people writing new implementations.

## Encapsulation and wire format

* What additional rules would independent implementers need for field
  encoding, the relationship between `Rpcid` and `S`, protocol versioning,
  malformed packets, and packet-size or path-MTU behavior?

* Specify constants, such as largest message length and number of priorities?

## Loss recovery and endpoint behavior

* Change to drive retransmission entirely from the client?

* Could sender and receiver state transitions be specified for packet
  loss, reordering, stale grants and cutoff updates, RESEND ranges,
  and ACK/NEED_ACK recovery?

## Security and resource limits

* Could contributors help identify appropriate protections against spoofed
  or replayed packets, forged retransmission or state-release requests,
  and denial-of-service attacks?

* What resource bounds and endpoint behavior should be specified for
  incomplete RPCs, reassembly, outstanding state, and unscheduled traffic?

## Congestion, priorities, and deployment

* What deployment assumptions should this document make about network
  congestion and coexistence with non-Homa traffic? Are additional
  requirements needed for priority mapping, fairness, starvation
  prevention, or network configuration?

* How to determine the limit for unscheduled bytes? Include in CUTOFFS packets?

* Ideally, packet spraying should be used in the switching fabric. Where
  the fabric uses flow hashing instead, senders can approximate spraying
  by varying the UDP source port (similar to [RFC8086]). Should this
  document recommend a particular policy for choosing source ports?

## Publication scope

* What publication category and IETF stream are appropriate for this
  document? Could the acknowledgments and other remaining editorial
  details also be finalized before RFC publication?

--- back
