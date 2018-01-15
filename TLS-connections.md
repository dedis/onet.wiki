This page is about the conode<->conode TCP connections.

The conode<->client connection is served via a vanilla Go web server, with [websocket](https://godoc.org/github.com/gorilla/websocket) framing. When it gets TLS, it can be via normal Go mechanisms, including using [autocert](https://godoc.org/golang.org/x/crypto/acme/autocert) to get certificates from LetsEncrypt. Even before we add TLS to the websocket server, we can use a reverse proxy that terminates the TLS connections and forwards the unencrypted connections to Onet's websocket server.

Goals:
* Always-on, zero config, even if that means that TLS is giving us confidentiality without authentication.
  * Only allow modern secure suites, like ECDHE-ECDSA-AES256-GCM-SHA384
  * automatic management of certificates
  * the certificate should provide proof that the conode's secret key is available to the other end of the TLS connection. This avoids MITM attacks where the MITM is speaking TLS to them and to us, but we can't detect that the MITM is seeing the decrypted messages. We can use [certificate extension fields](https://tools.ietf.org/html/rfc5280#section-4.2) to allow the certificate originator to add a signature proving that they are holding the conode's secret key.
* Though the default is to use TLS, it should still be possible to do unencrypted TCP if needed (for debugging, or for performance A/B testing, or compliance with anti-encryption regulations, etc)
  * The "Address" in the `private.toml` file will indicate if we are on `tcp://` or `tls://`.

Some design "features" to avoid:
* Making us depend on centralized CA infrastructure
* Making us depend on TLS 1.3 (not standardised yet, and implementations in Go and in other languages we want students to be using are prototype and/or bleeding edge)
* Using TLS for access control: ONet is designed so that the Router type can operate on different network protocols. Right now we have TCP (raw or with TLS) and Local. We do not have an additional one planned now, but 2 is already enough: if we add access control via TLS mutual authentication, then we do not get it in unencrypted TCP, or in Local. So, access control should be done in onet/Router.Start(), right after receiveServerIdentity. But also, see [issue 279](https://github.com/dedis/onet/issues/279), "receiveServerIdentity must check a signature".

Given the above, the proposed plan is:
1. implement conode-conode TLS for confidentiality only, with self-signed, internally generated TLS certificates
2. implement conode-client TLS on an opt-in basis. The server admin needs to configure the public name of the server, and optionally a private key and cert. If they do not give a cert and private key, then use Go's autocert. (But wait until the [current LetsEncrypt incident](https://community.letsencrypt.org/t/2018-01-09-issue-with-tls-sni-01-and-shared-hosting-infrastructure/49996) is solved.) When using LetsEncrypt, the server must run on port 443.
3. as a separate project, with a separate design document, implement access control based on the conode's public keys

### Status

The current TLS branch has the client checking the server's cert correctly. However, the client does not have access to the conode's private key (nor to the certMaker) in order to be able to present certs to the server. So the server cannot ask for client authentication.

Need to change NewTCPRouter to switch on connection type, and either make a TCPHost or a TLSHost. The TLSHost will hold a reference to the certMaker.