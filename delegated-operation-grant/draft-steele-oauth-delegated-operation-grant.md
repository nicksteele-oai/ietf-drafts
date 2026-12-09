---
title: "OAuth 2.0 Delegated Operation Grant (DOG)"
abbrev: "Delegated Operation Grant"
docname: draft-steele-oauth-delegated-operation-grant-latest
date:
v: 3
category: std
submissiontype: IETF
ipr: trust200902

author:
  - fullname: Nick Steele
    organization: OpenAI
    email: steele@openai.com

normative:
  RFC2119:
  RFC6265:
  RFC6749:
  RFC7515:
  RFC7519:
  RFC7800:
  RFC8174:
  RFC8414:
  RFC8707:
  RFC8725:
  RFC9700:
informative:
  RFC6838:
  RFC8693:
  RFC9421:
  RFC9449:
  RFC9530:
  I-D.ietf-oauth-deferred-token-response:
  DOG-EXCHANGE:
    title: "Delegated Operation Grant Issuance using Token Exchange and Workload Authorization Grants"
    author:
      - fullname: Pieter Kasselman
    target: https://github.com/PieterKas/draft-kasselman-oauth-dog-token-exchange
  I-D.ietf-oauth-identity-assertion-authz-grant:
  I-D.carleton-workload-authz-grant:
  I-D.rosomakho-oauth-txn-challenge:
...

--- abstract

This document defines the Delegated Operation Grant (DOG), an OAuth 2.0
authorization grant that lets an agent running in a less trusted environment
request access to a service on a user's behalf. After the user authenticates
and authorizes a set of operations, the authorization server verifies an
identity assertion or attestation from the user's device or platform. It
issues a signed JSON Web Token (JWT) binding the user's authorization to the
intended service and a key controlled by the trusted platform.

The platform stores the grant and can use it to authorize a web session for
an agent's cloud browser or an access token for a remote API client. It can
limit the operations and lifetime of either form of access for each task.
This document specifies the grant, the checks required to redeem it, and
how a web server can establish a delegated session for a browser.

--- middle

# Introduction

An agent may use a workload, such as a cloud browser or a remote API
client, to perform a task on a user's behalf. Giving the workload the
user's credentials or an existing session can allow it to perform
operations beyond those the user approved or retain access after the
task ends.

This document defines the Delegated Operation Grant (DOG), a signed
OAuth 2.0 grant that binds the user's approval to a specific service,
a set of operations, and a key held by a trusted platform. The platform
acts as the OAuth client and proves possession of the key when it
requests a web session or access token for a workload. The service
enforces the permitted operations and lifetime of that access. The
platform keeps the grant and private key out of the workload.

{::boilerplate bcp14-tagged}

# Overview

The user approves access to order history once. The platform can then
request five minutes of read access for a cloud browser today and for
an API client tomorrow, provided the grant is still valid. Each time,
the merchant checks the grant and decides whether to allow that task.
The merchant can deny the second request even if it allowed the first.

## Obtaining a DOG

The platform requests permission to read orders at the merchant. The
issuing authorization server verifies the user's approval and the
platform's identity and binds the DOG to the platform's key. The platform
keeps both the DOG and the private key. The user can close the sign-in
window before the cloud browser starts.

## Using a DOG

The workload asks the platform to read an order. The platform selects
the grant for that user, workload, and merchant. It proves possession
of the key when it presents the grant. The next step depends on how
the merchant accepts requests.

~~~ ascii-art
Workload          Platform          Authorization server       API
   | Read order      |                       |                  |
   |---------------->| DOG + proof           |                  |
   |                 |---------------------->|                  |
   |                 |<----------------------|                  |
   |                 | Access token          |                  |
   |                 | GET order with access token              |
   |                 |----------------------------------------->|
   |<----------------|<-----------------------------------------|
   | Order           |                                          |
~~~
{: title="The platform calls the API for the workload"}

~~~ ascii-art
Cloud browser     Platform                         Web server
   | Read order      |                                  |
   |---------------->| DOG + proof                      |
   |                 |--------------------------------->|
   |                 |<---------------------------------|
   |                 | Set-Cookie                       |
   |                 | GET order with Cookie            |
   |                 |--------------------------------->|
   |<----------------|<---------------------------------|
   | Order           |                                  |
~~~
{: title="The platform holds the delegated session cookie"}

Both examples show the platform forwarding requests. It can reuse a
valid credential for subsequent requests in the same authorized context.
Only the platform needs the DOG. A deployment can also let an isolated
browser use its own delegated session as described in {{use-web}}.

# Authorization and Issuance

In the authorization code flow, the platform requests access to a service
and a set of operations at the authorization server's authorization
endpoint (illustrated here as `/authorize`). The endpoint coordinates
user authentication
and authorization and returns the OAuth authorization response to the
platform ({{RFC6749}}, {{RFC9700}}). This document leaves the sign-in and
consent procedures, response handling, and evidence format to the deployment.

Before issuing a DOG, the server MUST verify an identity assertion or
attestation from the user's device or platform under its trust policy.
It MUST establish that the authenticated user's approval, the verified
identity, and the platform's proof key belong to the same authorization
transaction. If the device and platform differ, the server MUST verify that
the device authorized that platform and key. Evidence of device identity
alone cannot establish user consent.

The server delivers the DOG to the authenticated platform over a protected
channel. For example, the authorization response can carry an authorization
code that the platform redeems at the token endpoint. The DOG MUST NOT
appear in a redirect URL. This document defines no new OAuth response type.

## Issuance Using Token Exchange

An alternative described in {{DOG-EXCHANGE}} uses OAuth 2.0 Token Exchange
({{RFC8693}}). The platform presents a Workload Authorization Grant
({{I-D.carleton-workload-authz-grant}}) identifying the workload and a
subject token identifying the user. The workload identity tells the
issuer who will perform the task. Neither token alone establishes that
the user approved the requested operations.

If the issuer can verify an existing approval and the required identity
and key bindings, it can issue the DOG immediately. Otherwise, it can
defer the response ({{I-D.ietf-oauth-deferred-token-response}}). For
example, the platform directs the user to the issuer's interaction URI
to review the request and polls for the result. The issuer binds the approval
to the pending request and the same platform key. A pending response confers
no access.

This example leaves the exchange parameters to the issuance profile.
The same issuance checks apply in either flow. A workload acting solely
on its own behalf is outside this document's user delegation model.

# Delegated Operation Grant

The DOG follows the JWT structure of the Identity Assertion JWT
Authorization Grant (ID-JAG, {{I-D.ietf-oauth-identity-assertion-authz-grant}}).
The authorization server that accepts the DOG for the service is the
resource authorization server. It can also be the issuer of the DOG.
A web server can perform the resource authorization server role itself.
In that case, its configured issuer identifier is the audience. The
resource remains the website to which access is granted.

The issuer MUST sign the JWT ({{RFC7519}}) and set the protected JOSE
header parameter `typ` ({{RFC7515}}) to `oauth-dog+jwt`. This type is
reserved for DOGs within this profile. A DOG requires a platform proof
key, a single protected resource, and an explicit set of operations.
It does not use the ID-JAG type or prescribe the ID-JAG exchange.

The JWT MUST contain the following claims.

* `iss` identifies the authorization server.
* `sub` identifies the user within the issuer's namespace.
* `aud` identifies the resource authorization server by its issuer
  identifier ({{RFC8414}}), as a single string.
* `resource` identifies the protected resource by a single absolute URI
  without a fragment ({{RFC8707}}).
* `client_id` identifies the trusted platform's OAuth client at the resource
  authorization server. If the issuer uses a different client identifier,
  it MUST verify the mapping before issuing the grant.
* `cnf` identifies the platform's proof key ({{RFC7800}}).
* `scope` lists the approved operations as space-delimited OAuth scope
  values understood by the service.
* `iat` records the issuance time as a NumericDate.
* `exp` sets the latest time at which the grant can be used.
* `jti` identifies this grant instance for revocation.

The platform MUST protect the DOG and its private key from the workload.
It MUST select the grant from authenticated user and tenant context and
reject ambiguous matches. The workload cannot select another user's grant.

# Requesting Workload Access {#requesting-workload-access}

A workload requests access for a task through the platform. The platform
checks the request against the user's task and current policy. It MAY
request fewer operations or a shorter lifetime than the DOG allows.

The resource authorization server MUST reject a missing or incorrect
`typ`, including `oauth-id-jag+jwt`. It MUST validate the signature using
an allowed algorithm and a key associated with an issuer trusted to
delegate access for this user, client, and resource ({{RFC8725}}).
It MUST check all required claims and revocation status. It MUST reject
an expired grant, an `exp` at or before `iat`, or an `iat` in the future
beyond allowed clock skew.

The server MUST compare `aud` to its issuer identifier and `resource` to
the requested resource using exact string comparison. It MUST reject
either mismatch and verify that `client_id` identifies the requesting
platform. It MUST resolve the user in the issuer's namespace and restrict
the resulting access to the named resource.

The server MUST verify fresh proof of possession of the platform key. The proof MUST
cover this grant, the intended workload, and the requested limits. The service MUST
reject a replayed proof or a request whose limits it cannot enforce.

The service MUST limit access to the named user and to operations allowed
by the grant, the platform's request, and current service policy. Access
MUST expire by the earlier of the grant's expiry and any requested deadline.
Renewal MUST preserve these limits and requires a current authorization
decision. The service MUST NOT accept the DOG itself as an API access token.

## At a Resource Authorization Server

For API access, the platform presents the DOG and proof to the resource
authorization server. The server issues an access token for the API.
The platform can attach the token as it forwards each request. If the
token is DPoP-bound ({{RFC9449}}), the platform also generates a new
DPoP proof for each API request. A proof for the token endpoint cannot
be reused at the API.

## At a Web Server {#use-web}

A merchant that uses cookies can accept a DOG directly at a dedicated
HTTPS endpoint. The web server performs all the checks in
{{requesting-workload-access}} before it creates a session. It MUST NOT
accept a DOG addressed to a different authorization server, even if the
`resource` names its own website. Ordinary website requests carry the
session cookie, never the DOG.

For example, the platform sends the following request to an endpoint
configured for the merchant. The path, field names, and proof format
are illustrative. The grant, digest, and signature fields are
abbreviated and the message length is omitted.

~~~ http-message
POST /delegated-sessions HTTP/1.1
Host: shop.example
Content-Type: application/json
Content-Digest: sha-256=:...:
Signature-Input: sig1=...
Signature: sig1=:...:

{
  "grant": "<signed DOG>",
  "resource": "https://shop.example/",
  "workload": "browser-7",
  "scope": "orders.read",
  "lifetime": 300
}
~~~

Here the platform requests at most 300 seconds of access. It uses an
HTTP Message Signature ({{RFC9421}}) with the key identified by `cnf`.
The platform signs the method, target URI, content type, and
`Content-Digest` ({{RFC9530}}) with a creation time and a fresh nonce
as signature parameters. The server recomputes the digest over
the received body, checks the signature and creation time, and rejects
reuse of the signed nonce. This binds the grant, browser identifier,
and limits to one request. A proof covering only the method and URI
would leave the body unprotected.

On success the server MUST create a fresh session for the authorized
user and workload, independent of any existing user session. It MUST
associate the session with the grant and enforce its effective operations
and expiry on the server. It MUST return a new, unpredictable
session identifier in a `Secure`, `HttpOnly` cookie scoped to the
issuing host ({{RFC6265}}). If validation fails, the server MUST NOT
create or upgrade a session.

If at least 300 seconds remain on the grant and policy permits the
requested lifetime, the server can send the following response.

~~~ http-message
HTTP/1.1 200 OK
Cache-Control: no-store
Set-Cookie: sid=opaque; Secure; HttpOnly; Path=/; Max-Age=300
Content-Length: 0
~~~

In the forwarding example, the platform stores the cookie by user,
tenant, workload, and grant. It consumes the `Set-Cookie` header and
sends the cookie only on matching requests to the intended service.
For example, it forwards the browser's request over HTTPS as follows.

~~~ http-message
GET /orders/42 HTTP/1.1
Host: shop.example
Cookie: sid=opaque
~~~

Alternatively, the platform can place the new cookie in an isolated
cookie jar for that browser. How the platform provisions the browser
is outside this document's scope. Neither approach transfers the user's
login cookies.

The merchant returns order 42 if it belongs to the authorized user.
`POST /orders/42/cancel` fails even if the browser sends the same valid
cookie. Hiding the cancel button would leave the operation accessible
to a workload that constructs the request itself.

# Security and Privacy Considerations

Binding the DOG to the platform key does not bind a resulting session cookie
or access token to the workload. A stolen bearer credential can be used
within its limits. The service MUST enforce those limits on each operation,
including any operation that could create a more privileged session.

A platform MUST select the redemption endpoint from trusted configuration
and MUST NOT forward a DOG across redirects. It MUST isolate delegated cookies
by user, tenant, workload, and grant and discard them on withdrawal of
authorization. Cookie expiry alone cannot end access because a client
can replay a saved cookie. The web server MUST reject the session at or after
its server-side deadline and protect state-changing requests against
cross-site request forgery.

Approval of a class of operations does not establish approval of specific
transaction terms. Where individual approval is required, the service MUST
check the target and arguments and prevent duplicate effects. See
{{I-D.rosomakho-oauth-txn-challenge}} for one approach.

When the user withdraws authorization, the platform MUST stop using the
grant, discard pending results, and request revocation. The service MUST
reject new requests under a revoked grant. Existing sessions or access
tokens may remain usable until expiry unless the service checks current
authority at the point of use. A new grant MUST NOT reactivate an old one.

The issuer SHOULD use service-specific user identifiers and omit raw device
evidence from the DOG. Implementations MUST keep credentials and private
keys out of logs.

# IANA Considerations

This document proposes registration of the media type
`application/oauth-dog+jwt` under {{RFC6838}}.

* Type and subtype names: application and oauth-dog+jwt.
* Required and optional parameters: none.
* Encoding considerations: binary.
* Security and interoperability considerations: see the grant validation
  and security requirements in this document.
* Published specification: this document.
* Applications: OAuth authorization servers and trusted platforms.
* Additional information: no magic number, file extension, or Macintosh
  file type code.
* Contact: IETF OAuth Working Group.
* Author: Nick Steele.
* Intended usage: COMMON.
* Restrictions on usage: none.
* Change controller: IETF.

--- back

# Acknowledgments
{:numbered="false"}

Pieter Kasselman's description of DOG issuance and use in
{{DOG-EXCHANGE}} informed the two-phase overview and the examples of
platform-mediated API and web access.
