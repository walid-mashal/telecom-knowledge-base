# SIP and RTP

[Back to Voice and Messaging](README.md) · [Root glossary](../../README.md)

SIP is an application-layer signalling protocol used to create, modify and terminate sessions. It can support voice, video and other multimedia sessions. SIP signalling negotiates session parameters; it is not itself the voice-media transport.

RTP commonly carries time-sensitive media. RTCP provides related control and reception-quality reporting. Actual media transport may use other mechanisms depending on the application and negotiated session.

Common components include SIP User Agents, proxies, registrars, Session Border Controllers (SBCs) and media gateways. Their roles and deployment vary.

## References
- [IETF RFC 3261 — SIP](https://www.rfc-editor.org/rfc/rfc3261)
- [IETF RFC 3550 — RTP](https://www.rfc-editor.org/rfc/rfc3550)
