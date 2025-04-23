## Specifications

Stream Control Transmission Protocol (SCTP) Parameters: https://www.iana.org/assignments/sctp-parameters/sctp-parameters.xhtml

- [ ] [RFC 9260](https://datatracker.ietf.org/doc/html/rfc9260): Stream Control Transmission Protocol (SCTP)
  - [x] Parsers and factories.
- [ ] [RFC 9653](https://datatracker.ietf.org/doc/html/rfc9653): Zero Checksum for SCTP
  - [ ] Parameter Type 32769 (0x8001): Zero Checksum Acceptable Parameter
  - [ ] Parsers and factories.
- [ ] [RFC 8261](https://datatracker.ietf.org/doc/html/rfc8261): DTLS Encapsulation of SCTP Packets
  - "The SCTP port numbers are used for multiplexing and demultiplexing the SCTP associations carried over a single DTLS connection."
  - "The INIT and INIT-ACK chunk MUST NOT contain any IPv4 Address or IPv6 Address parameters."
  - "The INIT chunk MUST NOT contain the Supported Address Types parameter."
- [ ] [RFC 8260](https://datatracker.ietf.org/doc/html/rfc8260): Stream Schedulers and User Message Interleaving for SCTP
  - Chunk Type 64: Payload Data supporting Interleaving (I-DATA)
  - Chunk Type 194: I-FORWARD-TSN
  - [ ] Parsers and factories.
- [ ] [RFC 6525](https://datatracker.ietf.org/doc/html/rfc6525): SCTP Stream Reconfiguration
  - Chunk Type 130: Re-configuration Chunk (RE-CONFIG)
  - Parameter Type 13: Outgoing SSN Reset Request Parameter
  - Parameter Type 14: Incoming SSN Reset Request Parameter
  - Parameter Type 15: SSN/TSN Reset Request Parameter
  - Parameter Type 16: Re-configuration Response Parameter
  - Parameter Type 17: Add Outgoing Streams Request Parameter
  - Parameter Type 18: Add Incoming Streams Request Parameter
  - [ ] Parsers and factories.
- [ ] [RFC 5061](https://datatracker.ietf.org/doc/html/rfc5061): SCTP Dynamic Address Reconfiguration
  - Chunk Type 0xC1: Address Configuration Change Chunk (ASCONF)
  - Chunk Type 0x80: Address Configuration Acknowledgment (ASCONF-ACK)
  - Parameter Type 0x8008: Supported Extensions
  - Parameter Type 0xC001: Add IP Address
  - Parameter Type 0xC002: Delete IP Address
  - Parameter Type 0xC003: Error Cause Indication
  - Parameter Type 0xC004: Set Primary Address
  - Parameter Type 0xC005: Success Indication
  - Parameter Type 0xC006: Adaptation Layer Indication
  - Error Cause 0x00A0: Request to Delete Last Remaining IP Address
  - Error Cause 0x00A1: Operation Refused Due to Resource Shortage
  - Error Cause 0x00A2: Request to Delete Source IP Address
  - Error Cause 0x00A3: Association Aborted Due to Illegal ASCONF-ACK
  - Error Cause 0x00A4: Request Refused - No Authorization
  - [ ] Parsers and factories.
- [ ] [RFC 4895](https://datatracker.ietf.org/doc/html/rfc4895): Authenticated Chunks for SCTP
  - Chunk Type 15: Authentication Chunk
  - Parameter Type 32770 (0x8002): Random                             
  - Parameter Type 32771 (0x8003): Chunk List                         
  - Parameter Type 32772 (0x8004): Requested HMAC Algorithm Parameter 
  - Error Cause 261 (0x0105): Unsupported HMAC Identifier
  - [ ] Parsers and factories.
- [ ] [RFC 4820](https://datatracker.ietf.org/doc/html/rfc4820): Padding Chunk and Parameter for SCTP
  - Chunk Type 132 (0x84): Padding Chunk (PAD)
  - Parameter Type 32773 (0x8005): Padding
- [ ] [RFC 3758](https://datatracker.ietf.org/doc/html/rfc3758): SCTP Partial Reliability Extension
  - Chunk Type 192: Forward Cumulative TSN
  - Parameter Type 49152 (0xC000): Forward TSN Supported
  - [ ] Parsers and factories.
- [ ] [RFC 3873](https://datatracker.ietf.org/doc/html/rfc3873): SCTP Management Information Base (MIB)

## Resources

- "Stream Control Transmission Protocol (SCTP)": https://tnlandforms.us/ornlwww/netperf/sctp.html
- "SCTP state machine": https://tnlandforms.us/ornlwww/netperf/SCTPstate.png
- SCTP implementation in TypeScript: https://github.com/shinyoshiaki/werift-webrtc/blob/develop/packages/sctp/src/sctp.ts
