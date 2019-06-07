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

* It must be possible for the Node.js app to inject data messages into a mediasoup router so those messages are forwarded to endpoints via WebRTC DataChannel. And vice-versa: the Node.js extracts data messages sent by endpoints. To do it, the Node.js app:
  - must create a `PlainTransport` in the mediasoup router,
  - must call `produce()` on it with appropriate arguments to create a `DataProducer` instance,
  - must create a UDP+SCTP client that sends (and receives) SCTP packets (with the announced `id`) to the IP:port of the previously created mediasoup `PlainTransport`.

* Such a "UDP+SCTP client" could be a Node.js library/module (which for example uses the Node.js UDP stack stack plus the [node-sctp](https://github.com/latysheff/node-sctp) or [@nodertc/sctp](https://github.com/nodertc/sctp) Node.js libraries.
  - Of course, we (the mediasoup team) will provide with such a client, probably as a separate library.

**NOTE:** Whether SCTP over UDP (instead of SCTP over DTLS over UDP) is feasible or not depends on whether those SCTP libraries support it or not. Question made in both projects:

* https://github.com/latysheff/node-sctp/issues/3
* https://github.com/nodertc/sctp/issues/1



