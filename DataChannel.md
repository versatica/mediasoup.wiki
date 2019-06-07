Here the roadmap for adding DataChannel support to mediasoup. It includes a preliminary architecture design among other considerations (below) such as implementation details.


## Architecture

The DataChannel design and exposed API must follow the principles of the already exiting audio/video `Producer` and `Consumer` design in mediasoup v3. So, the DataChannel design must conform to the following requirements:

* The DataChannel message unit is a SCTP packet (in the same way, the message unit in audio/video is a RTP packet).

* There must two new classes: `DataProducer` and `DataConsumer` (in both mediasoup server and mediasoup-client).
  - A `DataProducer` represents a data channel source being injected into a mediasoup router. It's created on top of a transport that defines how the SCTP packets are carried.
  - `DataProducers` are created using the already existing [transport.produce()](https://mediasoup.org/documentation/v3/mediasoup/api/#transport-produce) JavaScript API with new arguments.
  - A `DataConsumer` represents a data channel source being forwarded from a mediasoup router to an endpoint. It's created on top of a transport that defines how the SCTP packets are carried.
  - `DataConsumers` are created using the already existing [transport.consume()](https://mediasoup.org/documentation/v3/mediasoup/api/#transport-consume) JavaScript API with new arguments.

* STCP messages can be injected into a mediasoup router on top of a [WebRtcTransport](https://mediasoup.org/documentation/v3/mediasoup/api/#WebRtcTransport) (so STCP over DTLS over UDP/TCP) and also on top of a [PlainRtpTransport](https://mediasoup.org/documentation/v3/mediasoup/api/#PlainRtpTransport) (so SCTP over UDP).
  - NOTE: We may want to rename `PlainRtpTransport` to `PlainTransport`.

* Similary to audio/video `Producers` and `Consumers`, it must be possible for the Node.js app running mediasoup to decide which endpoints consume (by meains of a `DataConsumer`) from a specific `DataProducer`.

* It must be possible for the Node.js app to inject data messages into a mediasoup router so those messages are forwarded to endpoints via WebRTC DataChannel. And vice-versa: the Node.js app extracts data messages sent by endpoints. To do it, the Node.js app:
  - must create a `PlainRtpTransport` in the mediasoup router,
  - must call `produce()` on it with appropriate arguments to create a `DataProducer` instance,
  - must create a UDP+SCTP client that sends (and receives) SCTP packets (with the announced `id`) to the IP:port of the previously created mediasoup `PlainTransport`.

* Such a "UDP+SCTP client" could be a Node.js library/module which, for example, uses the Node.js UDP stack stack plus the [node-sctp](https://github.com/latysheff/node-sctp) or [@nodertc/sctp](https://github.com/nodertc/sctp) Node.js libraries.
  - Of course, we (the mediasoup team) will provide with such a client, probably as a separate library.

**NOTE:** Whether SCTP over UDP (instead of SCTP over DTLS over UDP) is feasible or not depends on whether those SCTP libraries support it or not. Question made in both projects:

* https://github.com/latysheff/node-sctp/issues/3
* https://github.com/nodertc/sctp/issues/1


## Implementation at C++ level

The `WebRtcTransport` of mediasoup already has an (unused yet) API to send and receive DTLS application data:

* [DtlsTransport::SendApplicationData()](https://github.com/versatica/mediasoup/blob/v3/worker/src/RTC/DtlsTransport.cpp#L814)
* [WebRtcTransport::OnDtlsApplicationData()](https://github.com/versatica/mediasoup/blob/v3/worker/src/RTC/WebRtcTransport.cpp#L1600)

(we would add the same `OnDtlsApplicationData` callback into the `PlainRtpTransport` for SCTP over UDP)

So we need to plug a C++ SCTP stack to handle SCTP packets. It would be done within a new C++ class named `SctpHandler` or whatever.

As per now there are three C or C++ SCTP stacks out there we can consider:

* [medooze/libdatachannels](https://github.com/medooze/libdatachannels), whose API is exactly what we need (single thread, and provides an API to send and receive packets by letting the external application maange the socket, the DTLS, etc). Unfortunately it's nor finished neither active.

* [sctplab/usrsctp](https://github.com/sctplab/usrsctp), the "SCTP stack". Used by libwebrtc, Janus among many others. Problems:
  - It's multi-thread ([question](https://github.com/sctplab/usrsctp/issues/37)). We need a single-thread stack.
  - There is a [Pull Request](https://github.com/sctplab/usrsctp/pull/38) that makes it single thread, but was not merged.
  - Then [@lgrahl](https://github.com/lgrahl) said "No need to wait, you can use [usrsctp-neat](https://github.com/NEAT-project/usrsctp-neat) which will be merged back eventually", but that [did never happen](https://github.com/NEAT-project/usrsctp-neat/issues/10).
  - I also do not like the idea of integrating a library with more than 50 open issues, some of them definitively relevant as a [memory leak](https://github.com/sctplab/usrsctp/issues/255).
  - It does not provide a GYP file, so we should do it (plus PR of course).

* And then there is [rawrtc/rawrtc-data-channel/](https://github.com/rawrtc/rawrtc-data-channel/), which is a layer on top of usrsctp which, somehow, hiddes its multi-thread nature. Problems:
  - It depends on usrsctp, so same concerns as above apply (however my concerns could be wrong).
  - It also depends on re and rew C libraries (due the usage of some helpers and utils included in them). Not a super big problem, but I don't like the idea of having mediasoup depend on a C library that implements SIP, WebSocket, DNS, HTTP, etc.
  - It depends on `meson` and `ninja` for the building stage. This is a no-go for mediasoup. Users of mediasoup are supposed to just run `npm install mediasoup` and they are done. Current C/C++ dependencies of mediasoup include GYP files, and mediasoup includes `gyp` as a dependency, so the user does not need to install anything (other than make and gcc).
  - In other words, we should create GYP files for rawrtc-data-channel, usrsctp, re and rew libraries...
