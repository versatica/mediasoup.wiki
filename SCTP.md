## Specifications

- [ ] [RFC 9260](https://datatracker.ietf.org/doc/html/rfc9260): Stream Control Transmission Protocol (SCTP)
- [ ] [RFC 9653](https://datatracker.ietf.org/doc/html/rfc9653): Zero Checksum for SCTP
  - Parameter Type 32769 (0x8001): Zero Checksum Acceptable Parameter
- [ ] [RFC 6525](https://datatracker.ietf.org/doc/html/rfc6525): SCTP Stream Reconfiguration
  - Chunk Type 130: Re-configuration Chunk (RE-CONFIG)
  - Parameter Type 13: Outgoing SSN Reset Request Parameter
  - Parameter Type 14: Incoming SSN Reset Request Parameter
  - Parameter Type 15: SSN/TSN Reset Request Parameter
  - Parameter Type 16: Re-configuration Response Parameter
  - Parameter Type 17: Add Outgoing Streams Request Parameter
  - Parameter Type 18: Add Incoming Streams Request Parameter
- [ ] [RFC 4895](https://datatracker.ietf.org/doc/html/rfc4895): Authenticated Chunks for SCTP
  - Chunk Type 15: Authentication Chunk
  - Parameter Type 32770 (0x8002): Random                             
  - Parameter Type 32771 (0x8003): Chunk List                         
  - Parameter Type 32772 (0x8004): Requested HMAC Algorithm Parameter 
  - Error Cause 261 (0x0105): Unsupported HMAC Identifier
- [ ] [RFC 3758](https://datatracker.ietf.org/doc/html/rfc3758): SCTP Partial Reliability Extension
  - Chunk Type 192: Forward Cumulative TSN
  - Parameter Type 49152 (0xC000): Forward TSN Supported
- [ ] [RFC 3873](https://datatracker.ietf.org/doc/html/rfc3873): SCTP Management Information Base (MIB)

## Resources

- "Stream Control Transmission Protocol (SCTP)": https://tnlandforms.us/ornlwww/netperf/sctp.html
- "SCTP state machine": https://tnlandforms.us/ornlwww/netperf/SCTPstate.png
- SCTP implementation in TypeScript: https://github.com/shinyoshiaki/werift-webrtc/blob/develop/packages/sctp/src/sctp.ts
