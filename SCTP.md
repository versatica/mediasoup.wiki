## Specifications

- [ ] [RFC 9260](https://datatracker.ietf.org/doc/html/rfc9260): Stream Control Transmission Protocol (SCTP)
- [ ] [RFC 9653](https://datatracker.ietf.org/doc/html/rfc9653): Zero Checksum for SCTP
  - Chunk Parameter Type 32769 (0x8001): Zero Checksum Acceptable
- [ ] [RFC 6525](https://datatracker.ietf.org/doc/html/rfc6525): SCTP Stream Reconfiguration
  - Chunk Type 13: Outgoing SSN Reset Request Parameter
  - Chunk Type 14: Incoming SSN Reset Request Parameter
  - Chunk Type 15: SSN/TSN Reset Request Parameter
  - Chunk Type 16: Re-configuration Response Parameter
  - Chunk Type 17: Add Outgoing Streams Request Parameter
  - Chunk Type 18: Add Incoming Streams Request Parameter
- [ ] [RFC 4895](https://datatracker.ietf.org/doc/html/rfc4895): Authenticated Chunks for SCTP
   - It defines chunk type 192 (Authenticated Chunk).
- [ ] [RFC 3758](https://datatracker.ietf.org/doc/html/rfc3758): SCTP Partial Reliability Extension
   - It defines chunk type 192 (Forward Cumulative TSN).
- [ ] [RFC 3873](https://datatracker.ietf.org/doc/html/rfc3873): SCTP Management Information Base (MIB)

## Resources

- "Stream Control Transmission Protocol (SCTP)": https://tnlandforms.us/ornlwww/netperf/sctp.html
- "SCTP state machine": https://tnlandforms.us/ornlwww/netperf/SCTPstate.png
- SCTP implementation in TypeScript: https://github.com/shinyoshiaki/werift-webrtc/blob/develop/packages/sctp/src/sctp.ts
