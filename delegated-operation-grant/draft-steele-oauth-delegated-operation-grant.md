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
authorization grant for access to a service on behalf of a user by a
workload operating through a trusted platform. The grant binds the
operations authorized by the user to a protected resource and a key
controlled by the platform. The platform presents the grant and proves
possession of the key to obtain a web session or access token for the
workload. The authorization server verifies identity evidence from the
user's device or platform before issuing the grant. The service enforces
the limits of the grant when authorizing workload access.

--- middle

# Introduction

A platform that executes workloads on behalf of users needs to obtain
access to protected resources for each workload. A workload can be a
cloud browser or a remote API client. Providing the workload with the
user's credentials or an existing user session can authorize operations
beyond those approved for the workload and can permit access after the
task ends.

This document defines the Delegated Operation Grant (DOG), a signed
OAuth 2.0 authorization grant that represents a user's approval of a set
of operations at a protected resource. The trusted platform requests
and holds the DOG as the OAuth client. The platform presents the grant
and proves possession of the associated key when requesting a session
or access token for a workload. The service determines the permitted
operations and lifetime of the resulting access.

The platform protects the grant and its private key from the workload.
The workload requests access through the platform. The service enforces
the limits of the grant and the platform's request on each operation.

{::boilerplate bcp14-tagged}

# Overview

The DOG is issued to the platform after the user authorizes access to
a protected resource. The platform can subsequently request access for
a workload within the scope and lifetime of the grant. The authorization
server or web server validates the grant and the platform's proof of
possession before issuing a credential for the workload.

## Obtaining a DOG

The platform requests authorization for a set of operations at a
protected resource. The issuing authorization server verifies the user's
approval and the platform's identity and binds the DOG to the platform's
key. The platform retains the DOG and the private key for subsequent
requests. The user need not maintain an interactive sign-in session
while the workload executes.

## Using a DOG

The workload requests access to the resource through the platform. The
platform selects the grant for the user, workload, and resource and
presents it with proof of possession of the associated key. The following
examples show the platform obtaining an access token for an API and a
session cookie for a web server.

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

The platform can reuse a valid credential for subsequent requests in the
same authorized context. The platform can also provision an isolated
browser with a delegated session as described in {{use-web}}.

# Authorization and Issuance

In the authorization code flow, the platform sends an authorization
request to the authorization endpoint for a protected resource and a set
of operations. The authorization server coordinates user authentication
and authorization and returns the OAuth authorization response to the
platform ({{RFC6749}}, {{RFC9700}}). The procedures for authentication,
consent, response handling, and the format of identity evidence are
deployment specific.

Before issuing a DOG, the authorization server MUST verify an identity
assertion or attestation from the user's device or platform according to
its trust policy. The authorization server MUST establish that the
authenticated user's approval, the verified identity, and the platform's
proof key refer to the same authorization transaction. If the device and
platform differ, the authorization server MUST verify that the device
authorized the platform and key. Device identity evidence alone does
not establish user consent.

The authorization server delivers the DOG to the authenticated platform
over a protected channel. The authorization response can, for example,
carry an authorization code that the platform redeems at the token
endpoint. The DOG MUST NOT appear in a redirect URL. This document defines
no new OAuth response type.

## Issuance Using Token Exchange

{{DOG-EXCHANGE}} describes an issuance flow using OAuth 2.0 Token
Exchange ({{RFC8693}}). The platform presents a Workload Authorization
Grant ({{I-D.carleton-workload-authz-grant}}) identifying the workload
and a subject token identifying the user. The Workload Authorization
Grant identifies the workload performing the task. The subject token
identifies the user on whose behalf the workload acts. The authorization
server verifies the user's approval of the requested operations before
issuing the DOG.

The authorization server can issue the DOG immediately if it can verify
an existing approval and the required identity and key bindings. Otherwise,
it can defer the response ({{I-D.ietf-oauth-deferred-token-response}}).
For example, the platform directs the user to the authorization server's
interaction URI to review the request and polls for the result. The
authorization server binds the approval to the pending request and the
same platform key. A pending response confers no access.

The exchange parameters are left to the issuance profile. The
issuance checks in this section apply to both flows. A workload acting
solely on its own behalf is outside the scope of this document.

# Delegated Operation Grant

The DOG is a signed JWT used as an authorization grant. Its structure
follows the Identity Assertion JWT Authorization Grant (ID-JAG,
{{I-D.ietf-oauth-identity-assertion-authz-grant}}). The resource
authorization server accepts the DOG for the protected resource and
can also be the issuer of the DOG. A web server can perform the role
of resource authorization server. In that case, the audience is the
web server's configured issuer identifier and the resource identifies
the website for which access is granted.

The issuer MUST sign the JWT ({{RFC7519}}) and set the protected JOSE
header parameter `typ` ({{RFC7515}}) to `oauth-dog+jwt`. This type
identifies a DOG and is distinct from the ID-JAG type. A DOG MUST
identify a platform proof key, a single protected resource, and an
explicit set of operations. This document does not prescribe the
ID-JAG exchange.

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

The workload requests access for a task through the platform. The
platform checks the request against the user's task and current policy.
The platform MAY request a subset of the operations or a shorter lifetime
than the DOG permits.

The resource authorization server MUST reject a missing or incorrect
`typ` header parameter, including `oauth-id-jag+jwt`. It MUST validate
the signature using an allowed algorithm and a key associated with an
issuer trusted to delegate access for the user, client, and resource
({{RFC8725}}). It MUST verify all required claims and revocation status.
It MUST reject an expired grant, an `exp` at or before `iat`, or an
`iat` in the future beyond the allowed clock skew.

The resource authorization server MUST compare `aud` to its issuer
identifier and `resource` to the requested resource using exact string
comparison. It MUST reject either mismatch and verify that `client_id`
identifies the requesting platform. It MUST resolve the user in the
issuer's namespace and restrict access to the named resource.

The resource authorization server MUST verify fresh proof of possession
of the platform key. The proof MUST cover the grant, intended workload,
and requested limits. The service MUST reject a replayed proof or a
request whose limits it cannot enforce.

The service MUST limit access to the named user and to operations allowed
by the grant, the platform's request, and current service policy. Access
MUST expire by the earlier of the grant's expiry and any requested
deadline. Renewal MUST preserve these limits and requires a current
authorization decision. The service MUST NOT accept the DOG as an API
access token.

## At a Resource Authorization Server

For API access, the platform presents the DOG and proof of possession
to the resource authorization server. The resource authorization server
validates the grant and proof as described in {{requesting-workload-access}}
and issues an access token for the API. The platform can include the
access token in requests forwarded to the resource server.

If the access token is DPoP-bound ({{RFC9449}}), the platform generates
a new DPoP proof for each API request. The proof for the token endpoint
cannot be reused at the resource server.

## At a Web Server {#use-web}

A web server can act as the resource authorization server and accept
the DOG at a dedicated HTTPS endpoint. The web server MUST perform the
validation and authorization checks in {{requesting-workload-access}}
before issuing a session cookie. The `aud` claim MUST identify the
web server in its role as resource authorization server. The web server
uses the session cookie to authorize subsequent requests to the protected
resource.

### Example Request

The following non-normative example shows a platform request for a
session with a maximum lifetime of 300 seconds. The endpoint, request
members, and proof format are illustrative. The grant, digest, and
signature are abbreviated and the message length is omitted.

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

The example uses an HTTP Message Signature ({{RFC9421}}) with the key
identified by `cnf`. The platform signs the method, target URI, content
type, and `Content-Digest` ({{RFC9530}}) with a creation time and a
fresh nonce as signature parameters. The server recomputes the digest
over the received body, verifies the signature and creation time, and
rejects reuse of the signed nonce. The signed content includes the
grant, workload identifier, and requested limits.

### Session Issuance

On successful validation, the web server MUST create a new session
for the authorized user and workload, independent of any existing user
session. It MUST associate the session with the grant and enforce the
effective operations and expiry on the server. It MUST return a new,
unpredictable session identifier in a `Secure`, `HttpOnly` cookie scoped
to the issuing host ({{RFC6265}}). If validation fails, the web server
MUST NOT create or upgrade a session.

If at least 300 seconds remain on the grant and policy permits the
requested lifetime, the web server can return the following response.

~~~ http-message
HTTP/1.1 200 OK
Cache-Control: no-store
Set-Cookie: sid=opaque; Secure; HttpOnly; Path=/; Max-Age=300
Content-Length: 0
~~~

### Session Use

In the forwarding example, the platform stores the cookie by user,
tenant, workload, and grant. It consumes the `Set-Cookie` header and
includes the cookie only in matching requests to the intended service.
For example, the platform forwards the browser's request over HTTPS
as follows.

~~~ http-message
GET /orders/42 HTTP/1.1
Host: shop.example
Cookie: sid=opaque
~~~

Alternatively, the platform can provision the cookie in an isolated
cookie jar for the browser. Browser provisioning is outside the scope
of this document. Neither method transfers the user's login cookies.

For a grant with scope `orders.read`, the web server returns order 42
if it belongs to the authorized user. The web server rejects
`POST /orders/42/cancel` under the same session because the operation
is outside the authorized scope. The web server enforces the restriction
on the request regardless of the browser interface.

# Security and Privacy Considerations

## Credential Binding and Enforcement

The DOG is bound to the platform key. A resulting session cookie or
access token can be a bearer credential. An attacker who obtains such
a credential can exercise the operations it permits. The service MUST
enforce the limits of the grant on each operation, including operations
that could create a more privileged session.

The platform MUST select the redemption endpoint from trusted
configuration and MUST NOT forward the DOG across redirects. It MUST
isolate delegated cookies by user, tenant, workload, and grant and
discard them on withdrawal of authorization. The web server MUST
enforce the session deadline independently of cookie expiry because a
client can replay a saved cookie. The web server MUST protect
state-changing requests against cross-site request forgery.

## Transaction Authorization

Approval of a class of operations does not establish approval of
specific transaction terms. Where individual approval is required, the
service MUST check the target and arguments and prevent duplicate
effects. {{I-D.rosomakho-oauth-txn-challenge}} describes one approach.

## Withdrawal of Authorization

When the user withdraws authorization, the platform MUST stop using
the grant, discard pending results, and request revocation. The service
MUST reject new requests under a revoked grant. Existing sessions or
access tokens can remain usable until expiry unless the service checks
current authority at the point of use. A new grant MUST NOT reactivate
an old grant.

## Privacy

The issuer SHOULD use service-specific user identifiers and omit raw
device evidence from the DOG. Implementations MUST keep credentials
and private keys out of logs.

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
