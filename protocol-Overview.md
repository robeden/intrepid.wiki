[TOC]

----

Introduction
============

This page describes the Intrepid protocol specification. For source, see 
[IMessageEncoder](https://bitbucket.org/robeden/intrepid/src/98c12a2c6978dabeeda711e64c3087dd8814323c/src/main/java/com/starlight/intrepid/spi/mina/IMessageEncoder.java?at=master&fileviewer=file-view-default) 
and [IMessageDecoder](https://bitbucket.org/robeden/intrepid/src/98c12a2c6978dabeeda711e64c3087dd8814323c/src/main/java/com/starlight/intrepid/spi/mina/IMessageDecoder.java?at=master&fileviewer=file-view-default).

Intrepid uses big endian byte ordering.

The basic message format is as follows:

      --------------
     |              |
     |    Length    | - 2 or 4 bytes
     | (type + msg) |
     |              |
     |--------------|
     | Message Type | - 1 byte
     |--------------|
     |              |
    ~~~            ~~~
     |    Message   | - "Length" - 1 byte
    ~~~            ~~~
     |              |
      --------------

Length
------
The length field occupies either 2 or 4 bytes depending on the size required. If the 
payload (type + message) is less than or equal to 0x7fff, the length field will be two 
bytes. When four bytes are used, the high order bit is set.

For example, a message with a payload length of 15 would be encoded as `00 0F`. A message 
with a payload length of 32855 would be encoded as `80 00 80 57`.

Serialized Objects
------------------
Many values in the Intrepid protocol use serialized Java object. For more information 
regarding that protocol, see the [Object Serialization Stream Protocol](https://docs.oracle.com/javase/7/docs/platform/serialization/spec/protocol.html).


Protocol and Message Versioning
-------------------------------
During session initialization the protocol version is negotiated. In protocol versions
prior to 3, the protocol version was only used for determining whether or not major 
features (such as "session reconnect tokens" or "invocation acknowledgement") are enabled.
The exact message format was still largely controlled by a version field at the front of
every message.

In protocol version 3, this (mostly) changed so that the wire format of each message is
controlled by the protocol version. The main effect of this change is a more compact wire
format.

Negotiation of protocol version causes the highest version which both client and server
will accept to be used. In the event there is no overlap in acceptable versions, the
session handshake fails and the connection is broken.


Protocol Version-Specific Message Formats
=========================================

  * [[Version 2|Version2]]
  * [[Version 3|Version3]] (introduced in 1.7.0)