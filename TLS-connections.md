This page is about the conode<->conode TCP connections.

The conode<->client connection is served via a vanilla Go web server, with[websocket](https://godoc.org/github.com/gorilla/websocket) framing. If it gets TLS, it can be via normal Go mechanisms, including using [autocert](https://godoc.org/golang.org/x/crypto/acme/autocert) to get certificates from LetsEncrypt.

Goals:
* Always-on, zero config, even if that means that TLS is giving us confidentiality without authentication.
* Only allow modern secure suites, like ECDHE-ECDSA-AES256-GCM-SHA384.

Nice to have:
* Authentication, so that the TLS certificate used by the conode (both as a client and as a server) is associated with the public key of the conode.
* Mutual authentication, so that both client and server know the cert of the other one.

Some design "features" to avoid:
* Making us depend on centralized CA infrastructure
* Making us depend on TLS 1.3 (not standardised yet, and implementations in Go and in other languages we want students to be using are prototype and/or bleeding edge)
