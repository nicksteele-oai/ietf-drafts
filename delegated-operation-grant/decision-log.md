# Design decisions

The [editor's draft](draft-steele-oauth-delegated-operation-grant.md)
defines the OAuth 2.0 Delegated Operation Grant (DOG).

- The user's authorization and the device or platform identity evidence
  must refer to the same transaction.
- The platform holds the signed grant and its proof key. The workload
  requests access through the platform.
- The service enforces the grant and any narrower limits on the resulting
  session or access token. Platform key binding does not carry over automatically.
- A web server can act as the resource authorization server and issue a
  fresh, restricted session cookie. The grant must name that server as
  its audience. The user's existing session stays on the user's device.
- The request format, proof mechanism, and browser provisioning are
  illustrative. Token exchange with a Workload Authorization Grant is
  one issuance option. The same user approval and key checks apply.
- Revocation stops new issuance. Earlier cutoff of existing access requires
  enforcement at the service.
