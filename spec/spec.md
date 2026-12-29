
Enbox Connect Protocol
==================

**Specification Status:** Draft

**Latest Draft:**
  https://web5-connect-spec.pages.dev
<!-- -->

**Editors:**
~ [Liran Cohen](https://www.linkedin.com/in/itsliran/) (Enbox)

**Participate:**
~ [GitHub repo](https://github.com/enboxorg/web5-connect-spec)
~ [File a bug](https://github.com/enboxorg/web5-connect-spec/issues)
~ [Commit history](https://github.com/enboxorg/web5-connect-spec/commits/main)

------------------------------------

## Abstract

The Enbox Connect Protocol is how an application asks a user's wallet for
access to the user's [Decentralized Web Node](https://dwn-spec.pages.dev), and
how the wallet answers.

An application can ask for three things:

1. **Access.** The wallet installs the DWN modules the application needs,
   and issues time-limited permission grants to a *delegate* DID that the
   application controls. It also delivers the keys the delegate needs to read
   encrypted records.
2. **Renewal.** The wallet issues fresh grants to a delegate the application
   already has.
3. **Proof of identity.** The wallet proves, to a service the application
   names, that the user controls their DID.

The request and the response are signed and end-to-end encrypted. They travel
by one of three routes: through a **relay** with pre-approval verification
symbols, which lets the wallet be on another device and be reached by a QR
code or a link; through a **same-device redirect**, which navigates the
current browser tab to the wallet and returns via a fragment secret while the
ciphertext transits the relay; or directly between two browser windows, with
**`postMessage`**.

## Status of This Document

Enbox Connect Protocol is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). Earlier drafts were titled "Web5 Connect
Protocol". It is a companion to the
[DWN specification](https://dwn-spec.pages.dev) and the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev),
and describes the protocol as implemented by the reference implementation,
[enboxorg/enbox](https://github.com/enboxorg/enbox).

The specification will be updated to incorporate feedback. We encourage reviewers
to submit [GitHub Issues](https://github.com/enboxorg/web5-connect-spec/issues)
as the means by which to communicate feedback and contributions.

The key words "****MUST****", "****MUST NOT****", "****REQUIRED****",
"****SHALL****", "****SHALL NOT****", "****SHOULD****", "****SHOULD NOT****",
"****RECOMMENDED****", "****MAY****", and "****OPTIONAL****" in this document
are to be interpreted as described in [[spec:RFC2119]].

Where this document gives a number as what "the reference" client, wallet, or
relay does, the number is a default of the reference implementation and not a
requirement.

## Terminology

[[def:Client, Application]]
~ The application that sends a request.

[[def:Provider, Wallet]]
~ The software that holds the user's DIDs and keys. It shows the user the
request, and carries it out if the user approves.

[[def:Owner DID]]
~ The user's DID: the one whose node the application wants to use. In messages
it is called `providerDid`.

[[def:Delegate DID, Delegate]]
~ A DID that acts for the user within the limits of the grants it holds. The
wallet can create one for the application, or the application can supply one
of its own and keep the keys to itself.

[[def:Relay, Connect Server]]
~ An HTTP service that holds an encrypted request until the wallet collects
it, and an encrypted response until the application collects it. It cannot
read either.

[[def:Permission Grant, Permission Grants]]
~ A DWN record by which a DID authorizes another DID to act on its node, for a
stated scope and time. Defined in the
[DWN specification](https://dwn-spec.pages.dev).

[[def:Delegated Grant]]
~ A [[ref:Permission Grant]] with `delegated: true`. Its holder signs messages
*as* the grantor, rather than in its own name.

[[def:Session]]
~ The grants issued by one approval. They share an identifier and an expiry.

[[def:Grant Key]]
~ A record that gives the holder of a grant a key for reading encrypted
records. Defined in the DWN specification.

[[def:Owner Authentication Proof]]
~ A signature by the [[ref:Owner DID]] over a relying service's challenge and
over the request, proving who approved it. See
[Owner Authentication Proofs](#owner-authentication-proofs).

[[def:Wallet URI]]
~ The link, often shown as a QR code, that hands a request to a wallet on the
Relay Transport. It carries the request's location and its decryption key in
the URI fragment.

[[def:Handshake Key]]
~ An ephemeral X25519 public key (`walletEpk`) that the [[ref:Wallet]]
publishes to the [[ref:Relay]] before user approval so both sides can derive
[[ref:Verification Symbols]] and bind the response envelope's `apv` header.

[[def:Verification Symbols, Short Authentication String, SAS]]
~ Three distinct symbols (emoji and one-word label) derived symmetrically by
the [[ref:Application]] and [[ref:Wallet]] from their ephemeral X25519 keys
and the request transcript on the Relay Transport. The user matches them on
the wallet before approval.

[[def:DENIED Token]]
~ The literal string `DENIED`, sent in place of a response when the user
refuses the request.

## Overview

### Request Types

A request's `requestType` says what is being asked.

| Request Type | Wallet Behavior | Response |
|---|---|---|
| `connect`, or absent | Installs modules and issues grants to a delegate | A [`ConnectResponse`](#connectresponse) |
| `refresh` | Issues new grants to the delegate named in the request. It ****MUST NOT**** create a delegate | A `ConnectResponse` without `delegatePortableDid` |
| `authenticate` | Only proves the user's identity. It issues no grants and creates no delegate | A [`ConnectAuthenticationResponse`](#connectauthenticationresponse) |

A `connect` or `refresh` request may also ask for an
[[ref:Owner Authentication Proof]], and then receives one together with its
grants.

### The Relay Transport

The wallet may be on another device. The two sides share nothing but a relay
and what passes between them through the user: a QR code or link one way, and
three [[ref:Verification Symbols]] the other.

1. The application creates a throwaway signing DID, a throwaway X25519 key
   pair for the response (`responseKey`), a `nonce`, a `state`, and a random
   32-byte key. It signs the request, encrypts it with the key, and stores it
   on the relay ([`POST /connect/par`](#1-store-a-request-post-connectpar)).
2. It shows the user a [[ref:Wallet URI]] containing the request's location
   and the key, and polls the relay for the wallet's [[ref:Handshake Key]]
   (`GET /connect/handshake/:state`) and response (`GET /connect/token/:state.jwt`).
3. The wallet opens the URI, fetches the request from the relay, decrypts it,
   and checks its signature. Fetching atomically removes the request from the
   relay.
4. Before approval, the wallet creates an ephemeral X25519 [[ref:Handshake Key]]
   (`walletEpk`), derives three [[ref:Verification Symbols]] from `walletEpk`,
   `responseKey`, and the request transcript, and publishes `walletEpk` to
   `POST /connect/handshake`.
5. The application retrieves `walletEpk`, pins it, derives the same three
   symbols, and displays them to the user. The wallet asks the user to pick
   those three symbols from a shuffled 9-symbol set before carrying out the
   request (see [Provider Processing](#provider-processing)).
6. If verification and approval succeed, the wallet encrypts the response to
   `responseKey` with `apv` bound to `walletEpk.x`, and stores it on the relay
   (`POST /connect/callback`). If the user refuses, it stores `DENIED` instead.
7. The application collects the response, checks `apv` against the pinned
   `walletEpk.x`, decrypts and verifies the response, and reports completion
   (`POST /connect/complete`).

The pre-approval SAS check ties the request and response to the wallet in
front of the user before any DWN grants are minted. Anyone who intercepts the
QR code can read the request, but cannot spoof a response without matching the
symbols bound to the wallet's handshake key.

### The Redirect Transport

When a mobile browser cannot keep a popup opener channel open across
navigations, the application can navigate the current tab to the wallet while
passing ciphertext through the relay and a fresh 256-bit secret back in the
return URL fragment.

1. The application stores the sealed request on the relay with
   `reply.mode` set to `"redirect"`, persists only its ephemeral handshake
   state, and navigates to the [[ref:Wallet URI]] without polling the relay
   while away.
2. The wallet fetches and opens the request, optionally verifies `redirectUri`
   against the application origin's `/.well-known/enbox-app` manifest, runs
   approval, generates a 32-byte `responseSecret`, seals the response with
   `responseKey` and `responseSecret`, stores it on the relay, and navigates
   back to `<redirectUri>#enbox_state=<state>&enbox_key=<base64url(responseSecret)>`
   (or `#enbox_state=<state>&enbox_error=denied`).
3. On return, the application validates the fragment against its pending
   session, scrubs the fragment from the URL, fetches the single-use response
   from the relay, decrypts it with both `responsePrivateKey` and `enbox_key`,
   and reports completion.

See [Same-Device Redirect Transport](#same-device-redirect-transport).

### The Popup Transport

When the wallet is a web application in the same browser, no relay is needed.
The application opens the wallet in a popup, and the two exchange messages
with `postMessage`. The browser tells each side the other's origin, which
authenticates the channel without verification symbols.

1. The application opens the wallet's page in a popup and may send an
   `enbox-connect-hello` ping pinned to the wallet's origin so the wallet can
   verify the opener's origin even when the referrer is absent.
2. The wallet creates a throwaway X25519 key pair and posts its public key to
   the verified opener origin.
3. The application encrypts the request to that key and posts it.
4. The wallet decrypts and verifies the request, shows it to the user, carries
   it out, and posts the encrypted response, or `DENIED`.
5. The application decrypts and verifies the response, and posts an
   acknowledgement so that the wallet can close.

See [Browser Popup `postMessage` Transport](#browser-popup-postmessage-transport).

## The Relay

A [[ref:Relay]] is a small HTTP service with nine routes under one base URL,
here written `/connect`. A DWN server may host one (see the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev)).

It keeps five kinds of entries, each for **600 seconds**: an encrypted
request (by assigned request ID), a request-claimed boolean, a wallet's
ephemeral X25519 handshake public key (by `state`), an encrypted response or
literal `DENIED` (by `state`), and a response-completed boolean (by `state`).
The relay sees nothing else.

A relay:

- ****MUST**** store an entry durably before it answers `201`;
- ****MUST**** hand out each request and each response at most once, reading
  and removing the entry atomically so concurrent readers cannot both receive
  it;
- ****MUST**** validate `state` against `^[A-Za-z0-9_-]{1,256}$` on
  `POST /connect/callback`, `POST /connect/handshake`,
  `GET /connect/handshake/:state`, `POST /connect/complete`, and
  `GET /connect/complete/:state`, rejecting invalid values with `400`
  (`GET /connect/token/:state.jwt` does not validate `:state` syntax and
  returns `204` when absent);
- ****MUST**** reject malformed bodies and missing or empty required
  parameters with `400`;
- ****MUST**** enforce request body size limits — **256 KiB** on
  `POST /connect/par` and `POST /connect/callback`, and **4 KiB** on
  `POST /connect/handshake` and `POST /connect/complete` — rejecting oversized
  bodies with `413`;
- ****MUST**** send `Cache-Control: no-store` on every response (including
  errors and `204`); and
- ****MUST**** allow cross-origin requests from any origin
  (`Access-Control-Allow-Origin: *`,
  `Access-Control-Allow-Methods: GET, POST, OPTIONS`,
  `Access-Control-Allow-Headers` permitting `Content-Type` — such as
  `Content-Type` or `*` — and answering `OPTIONS` with `204`).

Relay routes are subject to the hosting server's rate limits. JSON status and
error responses carry `{ "ok": <boolean>, "status": { "code": <HTTP status>,
"message": <string> } }` (`ok` is `true` for `2xx` and `false` otherwise; for
example, `{ "ok": false, "status": { "code": 400, "message": "Bad Request" } }`).
`status.message` is a human-readable diagnostic string that varies by failure
cause; clients ****MUST**** branch on the HTTP status code rather than
`status.message`.

### 1. Store a Request (`POST /connect/par`)

Used by the application.

```http
POST /connect/par HTTP/1.1
Content-Type: application/json

{ "request": "<the encrypted request>" }
```

| Response | Meaning |
|---|---|
| `201` | Stored; JSON body `{ "request_uri": "https://relay.example/connect/authorize/<requestId>.jwt", "expires_in": 600 }` |
| `400` | Status envelope; malformed JSON, missing or empty `request`, or object `request` containing `request_uri` |
| `413` | Status envelope; body exceeds 256 KiB |

`request` is the non-empty encrypted request string (a JSON object carrying
`request_uri` ****MUST**** be rejected with `400`). `request_uri` is where a
wallet fetches it; relays ****SHOULD**** preserve the
`/connect/authorize/<requestId>.jwt` path structure so applications can derive
`requestId` for status queries.

### 2. Fetch a Request (`GET /connect/authorize/:requestId.jwt`)

Used by the wallet.

| Response | Meaning |
|---|---|
| `200` | The encrypted request, with `Content-Type: application/jwt` |
| `404` | Status envelope; unknown, expired, or already fetched |

A request can be fetched once. Fetching atomically removes it and marks it as
claimed.

### 3. Ask Whether a Request Was Fetched (`GET /connect/status/:requestId`)

Used by the application, so that it can show that a wallet has picked the
request up, and stop refreshing its QR code. `requestId` is the last path
segment of `request_uri`, without the `.jwt` suffix.

Always answers `200`, with `{ "claimed": true }` or `{ "claimed": false }`.
An unknown or expired request is `false`.

### 4. Publish a Handshake Key (`POST /connect/handshake`)

Used by the wallet before user approval on the Relay Transport. Its URL is the
request's `callbackUrl` with the last path segment replaced by `handshake`.

```http
POST /connect/handshake HTTP/1.1
Content-Type: application/json

{
  "state": "BuIh_cj2gukaJVU4JmkJ5Q",
  "walletEpk": {
    "kty": "OKP",
    "crv": "X25519",
    "x": "jZOuuZo39lnOAui2YmbmLXO9zLOjODQCBxKcJmbENBY"
  }
}
```

`walletEpk` ****MUST**** be a canonical X25519 public JWK without private
parameters (`kty: "OKP"`, `crv: "X25519"`, and a canonical 32-byte unpadded
base64url `x`). The relay stores only
`{ "kty": "OKP", "crv": "X25519", "x": "<x>" }`.

The entry is write-once per `state`:

| Response | Meaning |
|---|---|
| `201` | Status envelope (`ok: true`); stored the handshake key for `state` |
| `200` | Status envelope (`ok: true`); identical `walletEpk.x` is already stored for `state` |
| `400` | Status envelope; malformed body, invalid `state`, or invalid `walletEpk` |
| `409` | Status envelope; a different `walletEpk.x` is already stored, or completion is already recorded for `state` |
| `413` | Status envelope; body exceeds 4 KiB |

### 5. Fetch a Handshake Key (`GET /connect/handshake/:state`)

Used by the application, which polls it to obtain the wallet's ephemeral
handshake key. `:state` is percent-decoded. Reading is non-consuming.

| Response | Meaning |
|---|---|
| `200` | `{ "ready": false }` when not yet published, expired, or cleared; or `{ "ready": true, "walletEpk": { "kty": "OKP", "crv": "X25519", "x": "<x>" } }` |
| `400` | Status envelope; invalid or malformed `:state` |

### 6. Store a Response (`POST /connect/callback`)

Used by the wallet. This is the `callbackUrl` of the request's `reply`.

The body is either form-encoded (`Content-Type: application/x-www-form-urlencoded`,
`id_token=<response>&state=<state>`) or JSON (`Content-Type: application/json`,
`{ "id_token": "<response>", "state": "<state>" }`). `id_token` is the
non-empty encrypted response or `DENIED`.

The entry is write-once while unconsumed: re-posting an identical `id_token`
for a live `state` is idempotent (`201`), while posting a different `id_token`
for an unconsumed `state` ****MUST**** be rejected with `409`.

| Response | Meaning |
|---|---|
| `201` | Status envelope (`ok: true`); stored, or identical `id_token` already stored for `state` |
| `400` | Status envelope; malformed body, invalid `state`, or missing/empty `id_token` |
| `409` | Status envelope; a different `id_token` is already stored and unconsumed for `state` |
| `413` | Status envelope; body exceeds 256 KiB |

### 7. Fetch a Response (`GET /connect/token/:state.jwt`)

Used by the application, which polls it.

| Response | Meaning |
|---|---|
| `200` | The body is the encrypted response, or `DENIED`, with `Content-Type: application/jwt`. Fetching atomically removes the entry |
| `204` | There is no response yet, it has expired, it was already fetched, or `:state` is unknown |

A relay answers `204`, never `404`, when no entry is present for `:state` (it
does not reject invalid `:state` syntax with `400` on this route). An
application keeps polling on `204`, and ****SHOULD**** keep polling on any
other unsuccessful status too, until its own timeout.

### 8. Report That a Response Was Received (`POST /connect/complete`)

Used by the application, once, as soon as it has opened and verified the
response. It is best-effort: nothing depends on it but what the wallet shows.

```http
POST /connect/complete HTTP/1.1
Content-Type: application/json

{ "state": "BuIh_cj2gukaJVU4JmkJ5Q" }
```

Recording completion is idempotent (`201`) and also deletes any stored
handshake key for `state`.

| Response | Meaning |
|---|---|
| `201` | Status envelope (`ok: true`); recorded completion |
| `400` | Status envelope; malformed body or invalid/missing `state` |
| `413` | Status envelope; body exceeds 4 KiB |

### 9. Ask Whether a Response Was Received (`GET /connect/complete/:state`)

Used by the wallet, so that it can show the user that the application is
connected. Its URL is the request's `callbackUrl` with the last segment
replaced by `complete/<state>`, the `state` percent-encoded. `:state` is
percent-decoded.

| Response | Meaning |
|---|---|
| `200` | `{ "completed": true }` or `{ "completed": false }` |
| `400` | Status envelope; invalid or malformed `:state` |

### Finding a Wallet's Relay

An application needs to know which relay a wallet uses.

**The wallet's well-known document.** A web wallet publishes

```
GET https://<wallet origin>/.well-known/enbox-connect
```

```json
{ "connectServerUrl": "https://relay.example/connect" }
```

as JSON, readable from any origin. An application ****SHOULD**** fetch it
with a bounded timeout, ****MUST**** reject ASCII control characters
(`0x00`–`0x1F`, `0x7F`) in both the wallet origin and `connectServerUrl`
before URL parsing, and ****MUST**** accept only an `http:` or `https:` URL.
Non-2xx responses and malformed JSON documents are treated as discovery
failure.

**The user's wallets.** A DID can publish which web wallets it uses, with the
module `https://identity.foundation/modules/connect`. It holds at most one
`wallet` record, readable by anyone, whose data is
`{ "webWallets": ["https://wallet.example"] }`.

```json
{
  "module": "https://identity.foundation/modules/connect",
  "published": true,
  "metadata": {
    "title": "Connect",
    "description": "Wallet discovery information published by an identity owner.",
    "agentGuidance": "Stores a publicly readable singleton `wallet` record listing web wallet URLs (`webWallets`) associated with the DID for app-to-wallet discovery. Managed by wallet setup and connection flows rather than general record capture; wallet secrets and application data stay outside this module."
  },
  "types": {
    "wallet": {
      "schema": "https://identity.foundation/schemas/connect/wallet",
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "wallet": {
      "$recordLimit": { "max": 1 },
      "$actions": [ { "who": "anyone", "can": ["read"] } ]
    }
  }
}
```

::: note
`dwn://connect` is unrelated to this protocol. It is how a desktop
application announces a local DWN server; see the DWN Transport Protocol.
:::

## Requests and Responses

### `ConnectRequest`

```json
{
  "clientDid": "did:jwk:eyJrdHkiOiJPS1AiLCJjcnYiOiJFZDI1NTE5IiwieCI6Ik56LWF4V3M3NjNZcW1NUVZXUFdOVzJ2eWlfMWVLQWFRaWNzN2YtZ0xaVUEifQ",
  "appName": "Notes",
  "appIcon": "https://notes.example/icon.png",
  "applicationId": "https://notes.example",
  "clientMetadata": {
    "origin": "https://notes.example",
    "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)",
    "platform": "macOS",
    "language": "en-US",
    "languages": ["en-US", "en"],
    "timezone": "America/New_York"
  },
  "authentication": {
    "version": 1,
    "audience": "https://notes.example",
    "challenge": "OzcBUfNeDjydxX9F3oN2bmKdfgAHyzLa"
  },
  "permissionRequests": [
    {
      "moduleDefinition": {
        "module": "https://notes.example/modules/notes/v1",
        "published": true,
        "types": {
          "note": {
            "schema": "https://notes.example/schemas/note/v1",
            "dataFormats": ["application/json", "text/markdown"]
          }
        },
        "structure": {
          "note": {}
        }
      },
      "permissionScopes": [
        { "interface": "Modules", "method": "Query", "module": "https://notes.example/modules/notes/v1" },
        { "interface": "Messages", "method": "Read", "module": "https://notes.example/modules/notes/v1" },
        { "interface": "Records", "method": "Read", "module": "https://notes.example/modules/notes/v1" },
        { "interface": "Records", "method": "Write", "module": "https://notes.example/modules/notes/v1" },
        { "interface": "Records", "method": "Delete", "module": "https://notes.example/modules/notes/v1" }
      ]
    }
  ],
  "requestedSessionTtlSeconds": 86400,
  "requestType": "connect",
  "expectedProviderDid": "did:dht:i9xkp8ddcbcg8jwq54ox699wuzxyifsqx4jru45zodqu453ksz6y",
  "supportedDidMethods": ["did:dht", "did:jwk"],
  "nonce": "N8WrKpg8XNb9Wh_QuWlHbw",
  "state": "BuIh_cj2gukaJVU4JmkJ5Q",
  "responseKey": {
    "kty": "OKP",
    "crv": "X25519",
    "x": "Jm8Bu6RVgHAdojIx4k68U42MgRrlEYwDBGhNXHDdFWc"
  },
  "reply": {
    "mode": "direct_post",
    "callbackUrl": "https://dwn.example/connect/callback"
  }
}
```

- `clientDid` — ****REQUIRED****. A `did:jwk` with an Ed25519 key, created for this request. It ****MUST**** be the signer of the inner JWT.
- `appName` — ****REQUIRED****. A display name.
- `appIcon`, `applicationId`, `clientMetadata` — ****OPTIONAL****. Self-reported display hints. A wallet ****MUST NOT**** treat them as verified.
- `authentication` — ****OPTIONAL****; ****REQUIRED**** when `requestType` is `"authenticate"`. Asks for an [[ref:Owner Authentication Proof]]. An object with exactly:
  - `version` — the number `1`.
  - `audience` — an `https:` URL of at most 2048 characters with no user information, query, or fragment, written in its normalized form (either the bare origin, or the form a URL parser serializes it to).
  - `challenge` — 22 to 128 base64url characters, issued by the relying service for one use.
- `permissionRequests` — ****REQUIRED****. An array of `{ moduleDefinition, permissionScopes }` objects with no other properties. `moduleDefinition` is an authored DWN module definition (without wallet-supplied `$keyAgreement` or `$encryption`); `permissionScopes` is an array of DWN permission scopes for that module (see [Permission Model](#permission-model)). It is `[]` when `requestType` is `"authenticate"`.
- `requestedSessionTtlSeconds` — ****OPTIONAL****. The grant lifetime the application would like, in seconds. Advisory. It ****MUST**** be a finite number that rounds down to at least 1. Not allowed with `"authenticate"`.
- `delegateDid` — ****OPTIONAL****. A DID the application already controls and wants the grants issued to. ****REQUIRED**** for `"refresh"`; not allowed with `"authenticate"`; not allowed when `reply.mode` is `"redirect"` unless `requestType` is `"refresh"`. When omitted on `"connect"`, the wallet creates a new delegate DID and returns its keys in `delegatePortableDid`.
- `requestType` — ****OPTIONAL****. `"connect"` (the default), `"refresh"`, or `"authenticate"`.
- `expectedProviderDid` — ****OPTIONAL****. The owner DID the application expects. A wallet ****MUST**** refuse to answer as any other DID.
- `supportedDidMethods` — ****REQUIRED****. The DID methods the application accepts for the owner DID, such as `["did:dht", "did:jwk"]`.
- `nonce`, `state` — ****REQUIRED****. Non-empty random strings; clients ****SHOULD**** generate at least 128 bits of entropy (for example, 16 random bytes encoded as unpadded base64url). The response echoes both. When `reply.mode` is `"direct_post"` or `"redirect"`, `state` ****MUST**** match `^[A-Za-z0-9_-]{1,256}$`.
- `responseKey` — ****REQUIRED****. A fresh X25519 public key, as a canonical public JWK (`kty: "OKP"`, `crv: "X25519"`, canonical 32-byte unpadded base64url `x`, with no private part). The response is encrypted to it.
- `reply` — ****REQUIRED****. One of:
  - `{ "mode": "direct_post", "callbackUrl": "<url>" }` on the Relay Transport;
  - `{ "mode": "redirect", "callbackUrl": "<url>", "redirectUri": "<url>" }` on the Same-Device Redirect Transport; or
  - `{ "mode": "post_message" }` on the Popup Transport.
  - `callbackUrl` ****MUST**** be a valid `https:` URL (or `http:` on loopback `localhost`, `127.0.0.1`, or `[::1]`) of 1 to 2,048 characters with no whitespace, ASCII control characters, backslashes, user information, port `0`, or fragment.
  - `redirectUri` ****MUST**** satisfy all `callbackUrl` constraints, ****MUST NOT**** contain a query string (`?`), and ****MUST**** be in canonical URL form (matching the URL parser's serialized URL or bare origin).

A request that contains `authentication` is validated more strictly, because
the proof covers the whole request: `clientDid` ****MUST**** be a bare `did:jwk`
(no path, query, or fragment); `appName` is 1 to 256 characters; `nonce` and
`state` are 22 to 128 base64url characters; `permissionRequests` has at most 32
entries; `supportedDidMethods` has 1 to 8 distinct entries of the form
`did:<method>`; `callbackUrl`, when present, is 1 to 2048 characters; when
`reply.mode` is `"redirect"`, `redirectUri` ****MUST**** use `https:` and share
the exact origin of `authentication.audience`; and the request in canonical
form is at most 262,144 bytes (see
[Owner Authentication Proofs](#owner-authentication-proofs)).

### `ConnectResponse`

A delegation response ****MUST NOT**** contain `responseType`.

```json
{
  "providerDid": "did:dht:i9xkp8ddcbcg8jwq54ox699wuzxyifsqx4jru45zodqu453ksz6y",
  "delegateDid": "did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9",
  "aud": "did:jwk:eyJrdHkiOiJPS1AiLCJjcnYiOiJFZDI1NTE5IiwieCI6Ik56LWF4V3M3NjNZcW1NUVZXUFdOVzJ2eWlfMWVLQWFRaWNzN2YtZ0xaVUEifQ",
  "iat": 1780272000,
  "exp": 1780272600,
  "nonce": "N8WrKpg8XNb9Wh_QuWlHbw",
  "state": "BuIh_cj2gukaJVU4JmkJ5Q",
  "delegateGrants": [
    {
      "recordId": "bafyreig3v56ki2375j2s4m5u7u6n4f3q2v5w7x8y9z2a3b4c5d6e7f8g9h",
      "contextId": "bafyreig3v56ki2375j2s4m5u7u6n4f3q2v5w7x8y9z2a3b4c5d6e7f8g9h",
      "descriptor": {
        "interface": "Records",
        "method": "Write",
        "module": "https://identity.foundation/dwn/permissions",
        "modulePath": "grant",
        "recipient": "did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9",
        "tags": {
          "module": "https://notes.example/modules/notes/v1"
        },
        "dataCid": "bafkreihdwdcefgh4dqkjv67uzcmw7ojee6xedzdetojuzjevtenxquvyku",
        "dataSize": 302,
        "dataFormat": "application/json",
        "dateCreated": "2026-06-01T00:00:00.000000Z",
        "messageTimestamp": "2026-06-01T00:00:00.000000Z"
      },
      "encodedData": "eyJkYXRlRXhwaXJlcyI6IjIwMjYtMDYtMDJUMDA6MDA6MDAuMDAwMDAwWiIsInNjb3BlIjp7ImludGVyZmFjZSI6IlJlY29yZHMiLCJtZXRob2QiOiJSZWFkIiwibW9kdWxlIjoiaHR0cHM6Ly9ub3Rlcy5leGFtcGxlL21vZHVsZXMvbm90ZXMvdjEifSwiZGVsZWdhdGVkIjp0cnVlLCJjb25uZWN0U2Vzc2lvbiI6eyJpZCI6InNlc3NfOGYzYTFjMmUiLCJjcmVhdGVkQXQiOiIyMDI2LTA2LTAxVDAwOjAwOjAwLjAwMDAwMFoiLCJleHBpcmVzQXQiOiIyMDI2LTA2LTAyVDAwOjAwOjAwLjAwMDAwMFoiLCJhcHBOYW1lIjoiTm90ZXMifX0",
      "authorization": {
        "signature": {
          "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaWczdjU2a2kifQ",
          "signatures": [
            {
              "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpkaHQ6aTl4a3A4ZGRjYmNnOGp3cTU0b3g2OTl3dXp4eWlmc3F4NGpydTQ1em9kcXU0NTNrc3o2eSMwIn0",
              "signature": "MEUCIQDf1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w"
            }
          ]
        }
      }
    }
  ],
  "delegatePortableDid": {
    "uri": "did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9",
    "document": {
      "@context": ["https://www.w3.org/ns/did/v1"],
      "id": "did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9",
      "verificationMethod": [
        {
          "id": "did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9#0",
          "type": "JsonWebKey",
          "controller": "did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9",
          "publicKeyJwk": {
            "alg": "EdDSA",
            "crv": "Ed25519",
            "kid": "delegate-ed25519-0",
            "kty": "OKP",
            "x": "LpfV0AyXZpJ0IVdo68yBprAMRjPPnZp92w4iqu2hvfg"
          }
        }
      ],
      "authentication": ["did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9#0"],
      "assertionMethod": ["did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9#0"],
      "capabilityInvocation": ["did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9#0"],
      "capabilityDelegation": ["did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9#0"],
      "keyAgreement": ["did:jwk:eyJhbGciOiJFZERTQSIsImNydiI6IkVkMjU1MTkiLCJraWQiOiJkZWxlZ2F0ZS1lZDI1NTE5LTAiLCJrdHkiOiJPS1AiLCJ4IjoiTHBmVjBBeVhacEowSVZkbzY4eUJwckFNUmpQUG5acDkydzRpcXUyaHZmZyJ9#0"]
    },
    "metadata": {},
    "privateKeys": [
      {
        "alg": "EdDSA",
        "crv": "Ed25519",
        "d": "blgEg4ByowZHhjyf72q7bE1zAmYrbe4moVc0TKnVhPA",
        "kid": "delegate-ed25519-0",
        "kty": "OKP",
        "x": "LpfV0AyXZpJ0IVdo68yBprAMRjPPnZp92w4iqu2hvfg"
      },
      {
        "crv": "X25519",
        "d": "wmbgMZdCwzfyrLZvTqbt_jS1DwHu1SXLWytmshpt0Ss",
        "kid": "delegate-x25519-0",
        "kty": "OKP",
        "x": "Aoww6kbdmqQ9gStDZzjE56lta7sqfXbx89qyDZ6MX9s"
      }
    ]
  },
  "sessionRevocations": [
    {
      "grantId": "bafyreig3v56ki2375j2s4m5u7u6n4f3q2v5w7x8y9z2a3b4c5d6e7f8g9h",
      "revocationGrantId": "bafyreih4w67lj3486k3t5n6v8v7o5g4r3w6x8y9z0a3b4c5d6e7f8g9h0i"
    }
  ],
  "authenticationProof": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpkaHQ6aTl4a3A4ZGRjYmNnOGp3cTU0b3g2OTl3dXp4eWlmc3F4NGpydTQ1em9kcXU0NTNrc3o2eSMwIiwidHlwIjoiZW5ib3gtY29ubmVjdC1vd25lci1hdXRoZW50aWNhdGlvbitqd3QifQ.eyJhdWQiOiJodHRwczovL25vdGVzLmV4YW1wbGUiLCJleHAiOjE3ODAyNzIzMDAsImlhdCI6MTc4MDI3MjAwMCwiaXNzIjoiZGlkOmRodDppOXhrcDhkZGNiY2c4andxNTRveDY5OXd1enh5aWZzcXg0anJ1NDV6b2RxdTQ1M2tzejZ5Iiwibm9uY2UiOiJPemNCVWZOZURqeWR4WDlGM29OMmJtS2RmZ0FIeXpMYSIsInB1cnBvc2UiOiJlbmJveC1jb25uZWN0LWF1dGhlbnRpY2F0aW9uIiwicmVxdWVzdF9oYXNoIjoieUZuZzlHOTMtTTRzLWNXNnZZakdKMkRtSDVMeElDNUt5SVkxazh4MG9CMCIsInN1YiI6ImRpZDpkaHQ6aTl4a3A4ZGRjYmNnOGp3cTU0b3g2OTl3dXp4eWlmc3F4NGpydTQ1em9kcXU0NTNrc3o2eSJ9.MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWYwMTIzNDU2Nzg5YWJjZGVmMDEyMzQ1Njc4OWFiY2RlZg"
}
```

- `exp` is `iat + 600`.
- `delegateDid` is the DID the grants were issued to. When the request supplied `delegateDid`, it ****MUST**** be that DID.
- `delegatePortableDid` is present exactly when the wallet created the delegate DID. It is a portable DID object `{ uri, document, metadata, privateKeys }` containing the delegate's DID document (a single `#0` Ed25519 `JsonWebKey` verification method referenced across all verification relationships) and two private JWKs in `privateKeys`: the delegate's `Ed25519` signing key and the `X25519` private key converted from it. It ****MUST**** be absent when the request supplied `delegateDid`.
- `delegateGrants` contains every grant issued, as `RecordsWrite` messages with their data in `encodedData`: the session grants followed by their companion revocation grants (abbreviated to one grant in the example above for brevity).
- `sessionRevocations` pairs each session grant with its revocation grant (see [Provider Processing](#provider-processing)).
- `authenticationProof` is present exactly when the request contained `authentication`.

### `ConnectAuthenticationResponse`

An authentication-only response has exactly these eight properties, and no
delegation properties:

```json
{
  "responseType": "authentication",
  "providerDid": "did:dht:i9xkp8ddcbcg8jwq54ox699wuzxyifsqx4jru45zodqu453ksz6y",
  "aud": "did:jwk:eyJrdHkiOiJPS1AiLCJjcnYiOiJFZDI1NTE5IiwieCI6Ik56LWF4V3M3NjNZcW1NUVZXUFdOVzJ2eWlfMWVLQWFRaWNzN2YtZ0xaVUEifQ",
  "iat": 1780272000,
  "exp": 1780272600,
  "nonce": "N8WrKpg8XNb9Wh_QuWlHbw",
  "state": "BuIh_cj2gukaJVU4JmkJ5Q",
  "authenticationProof": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpkaHQ6aTl4a3A4ZGRjYmNnOGp3cTU0b3g2OTl3dXp4eWlmc3F4NGpydTQ1em9kcXU0NTNrc3o2eSMwIiwidHlwIjoiZW5ib3gtY29ubmVjdC1vd25lci1hdXRoZW50aWNhdGlvbitqd3QifQ.eyJhdWQiOiJodHRwczovL25vdGVzLmV4YW1wbGUiLCJleHAiOjE3ODAyNzIzMDAsImlhdCI6MTc4MDI3MjAwMCwiaXNzIjoiZGlkOmRodDppOXhrcDhkZGNiY2c4andxNTRveDY5OXd1enh5aWZzcXg0anJ1NDV6b2RxdTQ1M2tzejZ5Iiwibm9uY2UiOiJPemNCVWZOZURqeWR4WDlGM29OMmJtS2RmZ0FIeXpMYSIsInB1cnBvc2UiOiJlbmJveC1jb25uZWN0LWF1dGhlbnRpY2F0aW9uIiwicmVxdWVzdF9oYXNoIjoieUZuZzlHOTMtTTRzLWNXNnZZakdKMkRtSDVMeElDNUt5SVkxazh4MG9CMCIsInN1YiI6ImRpZDpkaHQ6aTl4a3A4ZGRjYmNnOGp3cTU0b3g2OTl3dXp4eWlmc3F4NGpydTQ1em9kcXU0NTNrc3o2eSJ9.MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWYwMTIzNDU2Nzg5YWJjZGVmMDEyMzQ1Njc4OWFiY2RlZg"
}
```

## Cryptography

A request or response is protected twice. It is first **signed**, as a JWT, so
that its recipient knows it was not altered. The JWT is then **encrypted**, as
a JWE, so that nobody else can read it.

### Signing

The payload is signed as a compact JWS ([[spec:RFC7515]]) with the header

```json
{
  "alg": "EdDSA",
  "kid": "did:jwk:eyJrdHkiOiJPS1AiLCJjcnYiOiJFZDI1NTE5IiwieCI6Ik56LWF4V3M3NjNZcW1NUVZXUFdOVzJ2eWlfMWVLQWFRaWNzN2YtZ0xaVUEifQ#0",
  "typ": "JWT"
}
```

- The signer is always a `did:jwk` with an Ed25519 key. A verifier
  ****MUST**** require `alg` to be `EdDSA` and `kid` to name a `did:jwk`, and
  takes the public key from the DID itself. Nothing is resolved over a
  network.
- A **request** is signed by the DID in its `clientDid`. A wallet ****MUST****
  reject a request whose signer is any other.
- A **response** is signed by the delegate, when the wallet created it; and
  otherwise by a `did:jwk` that the wallet creates for the one response.

The signature on a response shows only that the response is intact. It is not
by the [[ref:Owner DID]], and proves nothing about who approved the request.
What makes a response trustworthy is how it is encrypted, described next.
When an application needs proof of who approved, it asks for an
[[ref:Owner Authentication Proof]].

### Encryption

Every envelope is a 5-part compact JWE ([[spec:RFC7516]])
`<protected>..<iv>.<ciphertext>.<tag>` whose content is encrypted with
XChaCha20-Poly1305, `"enc": "XC20P"`:

- a 256-bit content encryption key;
- a random 24-byte nonce, in the JWE's initialization vector (`<iv>`);
- the ciphertext without authentication tag (`<ciphertext>`);
- the detached 16-byte Poly1305 authentication tag (`<tag>`);
- the ASCII bytes of the base64url-encoded protected header (`<protected>`) as additional authenticated data; and
- an empty encrypted-key part, since no key is wrapped.

The header always has `"cty": "JWT"`, and a `typ` of `enbox-connect-req` for a
request or `enbox-connect-res` for a response.

How the content encryption key is agreed depends on the envelope:

| Envelope | Algorithm | Content Encryption Key |
|---|---|---|
| Request on the Relay or Redirect Transport | `dir` | The random 32-byte key in the [[ref:Wallet URI]] |
| Request on the Popup Transport | `ECDH-ES` | Derived from the wallet's X25519 key, with `apv` bound to the wallet's origin |
| Response on the Relay Transport (`direct_post`) | `ECDH-ES` | Derived from the request's `responseKey`, with `apu` bound to `state` and `apv` bound to `walletEpk.x` |
| Response on the Redirect Transport (`redirect`) | `ECDH-ES` | Derived from `responseKey` with `apu` bound to `state` and no `apv`, strengthened via HKDF-SHA-256 with `responseSecret` |
| Response on the Popup Transport (`post_message`) | `ECDH-ES` | Derived from the request's `responseKey`, with `apu` bound to `state` and no `apv` |

A recipient ****MUST**** check, before anything else, that `alg` and `enc` are
exactly the ones this table gives for the envelope it expects, and that `typ`
and `cty` are as stated. It ****MUST**** reject any other envelope.

#### Deriving a Key with `ECDH-ES`

The sender creates a fresh X25519 key pair ([[spec:RFC7748]]) for the one
envelope, and puts the public key in the header as `epk`
(`{ "kty": "OKP", "crv": "X25519", "x": "<base64url>" }`, with no private or
extra parameters). Every X25519 public JWK in this protocol (`responseKey`,
`walletEpk`, and `epk`) ****MUST**** carry a canonical 32-byte unpadded
base64url `x` value (43 characters with zeroed trailing padding bits, matching
`^[A-Za-z0-9_-]{42}[AEIMQUYcgkosw048]$`). Both sides compute the X25519 shared
secret `Z`, the sender from its private key and the recipient's public key,
the recipient from its private key and `epk`.

An implementation ****MUST**** reject a `Z` that is all zeros, which is what a
malicious public key of low order produces. It ****MUST**** also refuse to
combine the two halves of the same key pair.

The key is then derived with the Concat KDF of [[spec:RFC7518]], section
4.6.2:

```
key = SHA-256(
  0x00000001 || Z ||
  uint32be(5) || "XC20P" ||
  uint32be(len(apu)) || apu ||
  uint32be(len(apv)) || apv ||
  uint32be(256)
)
```

`apu` and `apv` here are the *decoded* bytes of the header parameters of the
same names. An absent parameter is the empty string, and contributes only
`uint32be(0)`.

- **A popup request** has `apv`, the base64url encoding of the wallet's
  origin (for example `https://wallet.example`), and no `apu`. The wallet
  ****MUST**** check that `apv` is its own origin. A request encrypted for one
  wallet is thereby useless to another.
- **A Relay Transport (`direct_post`) response** has `apu` equal to the
  unpadded base64url encoding of the request's `state`, and `apv` equal to the
  verified [[ref:Handshake Key]]'s `walletEpk.x` directly (its 32 decoded bytes
  enter the Concat KDF as `apv`). The application ****MUST**** check that `apu`
  matches `state` and `apv` matches the pinned `walletEpk.x`.
- **A popup (`post_message`) or redirect (`redirect`) response** has `apu`
  equal to the unpadded base64url encoding of the request's `state`, and **no
  `apv`**. The application ****MUST**** check that `apu` matches `state` and
  ****MUST**** reject the response if `apv` is present.

```json
{
  "alg": "ECDH-ES",
  "enc": "XC20P",
  "typ": "enbox-connect-res",
  "cty": "JWT",
  "apu": "QnVJaF9jajJndWthSlZVNEpta0o1UQ",
  "apv": "jZOuuZo39lnOAui2YmbmLXO9zLOjODQCBxKcJmbENBY",
  "epk": {
    "kty": "OKP",
    "crv": "X25519",
    "x": "XDGgBcvJe7NdqS18OGAyK3w4XMvAMFNxLuPwR-6cPpw"
  }
}
```

#### Redirect Response Secret

On the Same-Device Redirect Transport (`reply.mode` of `"redirect"`), the
wallet generates a fresh 32-byte non-zero `responseSecret` and passes the
Concat KDF key once more through HKDF-SHA-256 ([[spec:RFC5869]]):

```
key = HKDF-SHA-256(
  ikm    = key,
  salt   = responseSecret,
  info   = UTF8("enbox/connect/v2/redirect-secret"),
  length = 32 bytes
)
```

Implementations ****MUST**** reject a `responseSecret` that is not 32 bytes or
is all zeros, and ****MUST NOT**** combine `responseSecret` with a
`direct_post` handshake `apv` on the same response. The `responseSecret`
travels solely in the return URL fragment (`enbox_key`) and never touches the
relay, so decrypting a redirect response requires both `responsePrivateKey`
and `enbox_key`.

#### Pre-Approval SAS Verification

On the Relay Transport (`reply.mode` of `"direct_post"`), the wallet and
application verify pairing **before** the wallet mints any delegate or grants,
using a Short Authentication String (SAS) of 3 distinct symbols from a
64-symbol palette.

**Deriving the three symbols.** Given the local X25519 private key
(`responsePrivateKey` on the application, or the ephemeral handshake private
key on the wallet), the exact sealed request string `requestJwe`, `state`,
`nonce`, `responseKey`, and `walletEpk`:

1. Validate that the local private key is an X25519 private JWK, that
   `responseKey` and `walletEpk` are canonical X25519 public JWKs, and that
   the local private key's `x` matches either `responseKey.x` or `walletEpk.x`;
   select the other public key as `peerPublicKey`.
2. Compute `Z = X25519(privateKey, peerPublicKey)` ([[spec:RFC7748]]).
   Implementations ****MUST**** reject an all-zero `Z` and ****MUST**** refuse
   to combine the two halves of the same key pair.
3. Compute `salt = SHA-256(UTF8(requestJwe))`.
4. Let `fields` be the 5 UTF-8 byte sequences:
   `["enbox/connect/v2/sas", state, nonce, responseKey.x, walletEpk.x]`.
5. Initialize an empty list `chosen`. For `counter = 0, 1, ..., 15` while
   `len(chosen) < 3`:
   - Encode `info` with big-endian 32-bit length prefixes so variable-length
     fields cannot collide across boundaries:
     ```
     info = uint32be(len(f0)) || f0 ||
            uint32be(len(f1)) || f1 ||
            uint32be(len(f2)) || f2 ||
            uint32be(len(f3)) || f3 ||
            uint32be(len(f4)) || f4 ||
            uint32be(counter)
     ```
   - Derive 32 bytes using HKDF-SHA-256 ([[spec:RFC5869]]):
     `derived = HKDF-SHA-256(ikm = Z, salt = salt, info = info, length = 32 bytes)`.
   - Iterate each octet `b` in `derived`: let `index = b & 0x3F` (`0..63`).
     If `index` is not already in `chosen`, append `index`. Stop once
     `len(chosen) == 3`.
6. If fewer than 3 distinct indices are obtained after 16 rounds, abort. Map
   the 3 indices through the normative 64-symbol palette below.

**64-Symbol Palette.**

| ID | Symbol | ID | Symbol | ID | Symbol | ID | Symbol |
|---:|---|---:|---|---:|---|---:|---|
| 0 | 🐶 Dog | 16 | 🍎 Apple | 32 | 🔥 Fire | 48 | 🔑 Key |
| 1 | 🐱 Cat | 17 | 🍌 Banana | 33 | 🌈 Rainbow | 49 | 🔒 Lock |
| 2 | 🦁 Lion | 18 | 🍉 Melon | 34 | ⛄ Snowman | 50 | 💎 Gem |
| 3 | 🐴 Horse | 19 | 🍓 Berry | 35 | 🌊 Wave | 51 | 👑 Crown |
| 4 | 🦄 Unicorn | 20 | 🥑 Avocado | 36 | 🚀 Rocket | 52 | 🎩 Hat |
| 5 | 🦊 Fox | 21 | 🍕 Pizza | 37 | ⛵ Boat | 53 | 👓 Glasses |
| 6 | 🐻 Bear | 22 | 🌮 Taco | 38 | 🚲 Bike | 54 | ☔ Umbrella |
| 7 | 🐼 Panda | 23 | 🍩 Donut | 39 | 🚁 Helicopter | 55 | ⏰ Clock |
| 8 | 🐸 Frog | 24 | ☕ Coffee | 40 | 🚂 Train | 56 | 💡 Bulb |
| 9 | 🐙 Octopus | 25 | 🍄 Mushroom | 41 | ⚓ Anchor | 57 | 📚 Books |
| 10 | 🦋 Butterfly | 26 | 🌵 Cactus | 42 | 🧭 Compass | 58 | 🎨 Palette |
| 11 | 🐢 Turtle | 27 | 🌻 Flower | 43 | 🎈 Balloon | 59 | 🧩 Puzzle |
| 12 | 🐳 Whale | 28 | 🌲 Tree | 44 | 🎁 Gift | 60 | 🔨 Hammer |
| 13 | 🦉 Owl | 29 | 🌙 Moon | 45 | 🎸 Guitar | 61 | 🧲 Magnet |
| 14 | 🐧 Penguin | 30 | ⭐ Star | 46 | 🎺 Trumpet | 62 | 🏆 Trophy |
| 15 | 🐝 Bee | 31 | ⚡ Bolt | 47 | 🔔 Bell | 63 | 🎯 Target |

**Verification requirements.**

- The wallet ****MUST**** generate a fresh ephemeral X25519 key pair for the
  handshake, publish `walletEpk` to `POST /connect/handshake`, and discard the
  ephemeral private key once the 3 symbols are derived.
- The wallet ****MUST**** present a uniformly shuffled set of 9 distinct
  symbols from the palette (the 3 derived target symbols plus 6 uniformly
  sampled non-target decoys) and verify that the user's unordered selection of
  3 symbols matches the exact 3 derived indices.
- Selection verification ****MUST**** be single-use per handshake (any failed
  selection permanently invalidates that handshake) and ****MUST**** succeed
  before the wallet creates a delegate, modifies modules, or issues grants.
- The application ****MUST**** pin the first valid `walletEpk.x` received from
  `GET /connect/handshake/:state`, ****MUST**** reject any conflicting
  subsequent `walletEpk.x`, and ****MUST**** display the 3 derived symbols
  (both emoji and label).
- On a `direct_post` relay channel, the wallet ****MUST**** set `apv` to
  `walletEpk.x` on the sealed response, and the application ****MUST****
  reject any non-`DENIED` response that arrives without a verified `walletEpk`
  or whose `apv` does not match the pinned `walletEpk.x`.

#### Checking a Response

Having decrypted a response and verified its signature, an application
****MUST**** check, using the current Unix time in whole seconds (`now`), that:

- `aud` is the `clientDid` of its request;
- `nonce` and `state` are those of its request;
- `providerDid` is the `expectedProviderDid` of its request, if it set one; and
- `exp > iat`, `iat <= now + 60`, and `now < exp`.

## Owner Authentication Proofs

When a request contains `authentication`, whatever its `requestType`, the
wallet answers with an [[ref:Owner Authentication Proof]]: a signature by the
owner DID itself, over the relying service's challenge and over the request
exactly as the client sent it.

The delegate credentials of a `connect` response show what an application may
do. They do not prove who approved it, because the response is not signed by
the owner DID. A service that signs users in needs the proof.

### Proof Compact JWS Format

A proof is a Compact JWS.

- **Protected header**, with exactly these three properties:
  ```json
  {
    "alg": "EdDSA",
    "kid": "did:dht:i9xkp8ddcbcg8jwq54ox699wuzxyifsqx4jru45zodqu453ksz6y#0",
    "typ": "enbox-connect-owner-authentication+jwt"
  }
  ```
  `alg` follows from the signing key: `EdDSA` for Ed25519, `ES256K` for
  secp256k1, `ES256` for P-256. The signature is always 64 bytes; for the two
  ECDSA algorithms it is fixed-width `R || S` (never ASN.1 `DER`), and verifiers
  ****MUST**** accept both low-`S` and high-`S` signatures.
- **Payload**, with exactly these eight properties:
  ```json
  {
    "iss": "did:dht:i9xkp8ddcbcg8jwq54ox699wuzxyifsqx4jru45zodqu453ksz6y",
    "sub": "did:dht:i9xkp8ddcbcg8jwq54ox699wuzxyifsqx4jru45zodqu453ksz6y",
    "aud": "https://notes.example",
    "nonce": "OzcBUfNeDjydxX9F3oN2bmKdfgAHyzLa",
    "request_hash": "yFng9G93-M4s-cW6vYjGJ2DmH5LxIC5KyIY1k8x0oB0",
    "purpose": "enbox-connect-authentication",
    "iat": 1780272000,
    "exp": 1780272300
  }
  ```
- **Serialization**: the header and the payload are each written in the
  canonical form described below, then base64url-encoded. The signature is
  over the ASCII string `<header>.<payload>`.
- **Lifetime and size**: `iat` and `exp` are non-negative safe integers; a
  wallet sets `exp` to `iat + 300`. Using the current Unix time in whole
  seconds (`now`), a verifier rejects a proof when `iat < 0`, `exp <= iat`,
  `exp - iat > 300`, `iat > now + 30`, or `now >= exp`. A proof is at most
  `16,384` characters.
- **`request_hash`** is the unpadded base64url SHA-256 digest of the UTF-8
  bytes of the request's *canonical JSON form* (the Connect canonical JSON
  profile):
  - Compact JSON with no whitespace, absent properties omitted, object keys
    sorted by UTF-16 code unit (so supplementary characters `U+10000+` sort
    before `U+E000..U+FFFF`), finite numbers formatted per [[spec:RFC8785]]
    (integer-valued floats omit `.0`; `-0` serializes as `0`), and strings
    escaped per RFC 8785. Only plain objects, arrays, strings, finite numbers,
    booleans, and `null` are allowed, up to `262,144` bytes and 32 levels deep.
  - **Deviation from strict RFC 8785 §3.2.2.2:** unpaired UTF-16 surrogates
    (`U+D800`–`U+DFFF`) are escaped as lowercase `\uXXXX` rather than rejected.
    Clients ****SHOULD NOT**** emit unpaired surrogates so standard RFC 8785
    libraries interoperate on ordinary Unicode requests.

### Wallet and Verifier Requirements

A **wallet** that produces a proof:

- ****MUST**** know the origin of the requester by its own means, not from the
  request: from the browser, on the popup transport, or from the relying
  service's own policy, on the relay transport. That origin ****MUST**** be
  `https:` and ****MUST**** equal the origin of `request.authentication.audience`.
- ****MUST**** sign as an identity it owns. A delegate cannot produce a proof.
- ****MUST**** sign with a key listed uniquely under both `authentication` and
  `verificationMethod` in the owner DID's document, with `controller` equal to
  the owner DID. A relative reference such as `#key-1` is read as
  `<providerDid>#key-1`. A document with more than 64 `authentication` or
  `verificationMethod` entries is refused.
- ****SHOULD**** choose and check the key before it changes anything, but sign
  only at the end of the approval, so that the time the approval takes does
  not eat into the proof's 300 seconds.

A **verifier**:

- ****MUST**** check that each of the three parts of the proof is unpadded
  base64url; that `kid` is at most 2048 characters and has the form
  `<providerDid>#<fragment>`; and that `providerDid` is a bare DID of at most
  2048 characters, differs from `clientDid` and from `delegateDid`, uses one of
  the request's `supportedDidMethods`, and equals `expectedProviderDid` when
  the request set one.
- ****MUST**** resolve `providerDid` afresh, refuse a deactivated DID or a
  document whose `id` does not equal `providerDid` or that has more than 64
  `authentication` or `verificationMethod` entries, and verify that `kid`
  resolves uniquely under `authentication` (and, if referenced by string, once
  in `verificationMethod`), has `controller` equal to `providerDid`, and yields
  a public JWK (no private parameters such as `d` or `k`). If the key has an
  `alg`, it ****MUST**** match the proof's.
- ****MUST**** check that `iss` and `sub` are `providerDid`; that `aud`, `nonce`,
  and `request_hash` match the request it issued; and that `purpose` is
  `enbox-connect-authentication`.
- ****MUST**** check the time window, re-check it after DID resolution and
  **before** consuming the replay challenge (so an expired proof cannot burn an
  outstanding challenge), and check it again immediately before accepting the
  proof.
- ****MUST****, if it is a relying service, consume each `(audience, challenge)`
  pair durably and atomically, so that a proof is accepted once. A client
  running in a browser can verify a proof cryptographically but cannot provide
  this guarantee; the service the user is signing in to has to.
- reports failure as one of: `invalid-request`, `invalid-proof`,
  `unsupported-key`, `invalid-signature`, `context-mismatch`, `expired-proof`,
  `did-resolution`, `replayed-proof`.

A client that asks for a proof ****MUST**** give the exact request to the
relying service *before* sending it to the wallet, so that the service can
later recompute `request_hash`. A response that lacks a proof that was asked
for, or carries one that was not, ****MUST**** be rejected.

## Provider Processing

This section defines what a wallet does with a `connect` or `refresh` request
the user approves. An `authenticate` request involves none of it: the wallet
only produces the [[ref:Owner Authentication Proof]].

The work has an order, because each step depends on the one before. A wallet
****MUST NOT**** send an approving response unless every step marked
*required* has succeeded.

### Before Changing Anything

A wallet first checks the request, and refuses it if any check fails:

1. If `expectedProviderDid` is set, the identity that answers ****MUST**** be that DID.
2. Every `moduleDefinition` is a valid *authored definition* (normalized module URI, no duplicate modules, satisfying DWN structure and policy rules with no `$keyAgreement` or `$encryption` anywhere — encryption keys always come from the wallet).
3. Every scope in `permissionScopes` is a valid DWN permission scope whose `module` equals its `moduleDefinition.module`.
4. No scope is `Modules`/`Configure` (the wallet installs modules itself), and no scope is `Records`/`Query`, `Records`/`Subscribe`, or `Records`/`Count` (clients ****MUST**** request `Records`/`Read` instead).
5. `requestedSessionTtlSeconds`, if present (and not overridden by a wallet-approved TTL), is finite and rounds down to at least 1.
6. If the request contains `authentication`, the checks in [Wallet and Verifier Requirements](#wallet-and-verifier-requirements) pass.

### The Delegate

- If the request has no `delegateDid`, the wallet creates the delegate: a new
  `did:jwk` with an Ed25519 key (with `use` omitted on the JWK). It returns the
  delegate's keys in `delegatePortableDid`, including the X25519 private key
  converted from the Ed25519 seed (`SHA-512(seed)[0..31]` clamped per
  [[spec:RFC8032]]), which is the delegate's root key for DWN encryption.
- If the request has a `delegateDid`, that DID is the delegate, and the wallet
  returns no key material. `delegateDid` ****MUST**** be a bare DID; if it is a
  `did:jwk` and the session requires grant keys, its JWK ****MUST**** omit
  `"use": "sig"` so that `did:jwk` resolution exposes `#0` under `keyAgreement`.

### The Session

The grants of one approval form a session. Its lifetime is the value the user
approved, or else `requestedSessionTtlSeconds`, or else **3600 seconds**; in
every case at most **7,776,000 seconds** (90 days). Every grant of the session
expires at the same instant.

Each session grant carries a `connectSession` object in its data, so that a
wallet can later show the user which application holds which grants:

| Property | Limit | Meaning |
|---|---|---|
| `id` | 128 characters | ****REQUIRED****. An identifier shared by the grants of one approval |
| `createdAt`, `expiresAt` | | ****REQUIRED****. Timestamps. `expiresAt` equals the grants' `dateExpires` |
| `applicationId` | 512 | From the request |
| `appName` | 128 | From the request |
| `appIcon` | 2048 | From the request |
| `origin` | 512 | The requester's origin. A wallet that knows the origin by its own means (see [Browser Popup `postMessage` Transport](#browser-popup-postmessage-transport)) ****MUST**** use that value instead of the request's |
| `userAgent` | 512 | From `clientMetadata` |
| `platform` | 128 | From `clientMetadata` |
| `language` | 64 | From `clientMetadata` |
| `languages` | 16 entries of 64 | From `clientMetadata` |
| `timezone` | 128 | From `clientMetadata` |
| `transport` | | `"relay"` or `"postMessage"` |

Everything except `id`, `createdAt`, `expiresAt`, and a wallet-verified
`origin` is the application's own claim. A wallet omits empty (`""`) optional
string values (and empty entries in `languages`) and truncates remaining values
to the limits above. `connectSession` has no effect on authorization.

### Modules (required)

For each requested module, the wallet makes sure the owner's nodes have it
installed. Whenever a module requires key agreement (`encryptionRequired: true`
on any type, or `$role: true` on any path in `structure`), the wallet derives
the owner's module and path keys as the
[DWN specification](https://dwn-spec.pages.dev#module-keys) defines and injects
`$keyAgreement` onto **both** top-level `definition.$keyAgreement` **and every
non-`$ref` rule set in `structure`**. Before installation, the prepared
definition ****MUST**** satisfy all DWN `ModulesConfigure` validation rules
(including required `$keyAgreement` keys).

Two definitions have the same *authored policy* when they match under
[Module Policy Equality](https://dwn-spec.pages.dev#module-policy-equality) in
the DWN specification.

| Installed on the owner's node | The wallet |
|---|---|
| Nothing | Installs the requested definition |
| Same authored policy, missing `$keyAgreement` on top-level `definition` or any non-`$ref` path when key agreement is required | Re-installs the existing definition with owner keys on all of them, keeping its `metadata` |
| Same authored policy, with the owner's keys | Does nothing |
| A different authored policy | ****MUST NOT**** replace it unless the user explicitly approves the replacement |
| Any definition whose `$keyAgreement` keys are not the owner's | ****MUST**** refuse the request |

When a module is already installed on the owner's nodes with the same authored
policy, a wallet preserves the owner's existing `metadata` and ****SHOULD****
display it rather than the requester's.

A module that is requested with no scopes and is named in another requested
module's `uses` is a dependency. If it is already installed, the installed
definition is kept provided its imported module contracts remain compatible
with every explicit consumer's requested imports. A module ****MUST**** be
installed after every module it `uses`, propagating any already-installed
`uses` prerequisites to remote endpoints that lack them before configuring the
dependent module.

The wallet installs each module on the owner's endpoints. Before it continues,
it ****MUST**** confirm, by querying, that every endpoint it could reach now
holds the definition, and it ****MUST**** have reached at least one.

### Session Grants (required)

For each requested scope the wallet writes one [[ref:Permission Grant]] from
the owner to the delegate, with the scope exactly as requested, the session's
expiry, and the `connectSession` object.

| Scope | Delegated |
|---|---|
| `Records`/`Read`, `Records`/`Write`, `Records`/`Delete` | `true` |
| `Messages`/`Read` | `true` |
| `Modules`/`Query` | `false` |

Each grant ****MUST**** be accepted (status `202`, or `409` if it is already
there) by at least one of the owner's remote endpoints before the wallet
responds. The delegate will present the grant to those endpoints, and a grant
they do not hold authorizes nothing.

### Grant Keys (required)

A grant conveys authority (see
[Grant Key Coverage](https://dwn-spec.pages.dev#grant-key-coverage) in the DWN
specification) but no decryption keys. For each session grant **without a
`contextId` restriction** on a module that requires key agreement
(`encryptionRequired: true` on any type, or `$role: true` on any path), the
wallet delivers the following keys:

| Scope (no `contextId`) | Keys to deliver per grant |
|---|---|
| `Records`/`Read` on the whole module (`modulePath` omitted) | The module key |
| `Records`/`Read` on a subtree (`modulePath` set) | The subtree key and the distinct local role keys named by read actions in that subtree |
| `Records`/`Write` | Only local role keys at or below `modulePath`, or all local role keys when `modulePath` is omitted |

For each grant, the wallet writes one record for each distinct key in the
table. If two grants require the same key, the wallet writes a separate record
for each grant, using that grant's ID. An empty delivery set requires no grant
key records. Grant-key derivation and wrapping ****MUST**** use the
prepared/installed module definition (with the owner's `$keyAgreement` public
keys present).

- For a delegate the wallet created, the wallet writes `grantKey` records
  encrypted to the delegate's derived key at
  `["modulePath", "https://identity.foundation/dwn/modules/encryption", "grantKey"]`.
- For a delegate the application supplied, the wallet resolves the delegate's
  agreement key (`keyAgreement[0]`, accepting X25519 or converting an Ed25519
  key via the birational map to X25519) **only if at least one grant has a
  non-empty delivery set**, and writes `wrappedGrantKey` records wrapped to
  that root X25519 key.

For example:

- A whole-module `Records`/`Read` grant (`modulePath` omitted) delivers one
  module key, from which the delegate derives all descendant path keys.
- A write-only grant on an encrypted module with no roles (even with
  `modulePath` omitted) yields an empty delivery set, writes no grant key
  records, and does not resolve a supplied delegate's agreement key.
- A `Records`/`Read` grant on `thread` and a `Records`/`Write` grant on
  `thread` that both require the `thread/member` role key produce two separate
  `thread/member` role-key records with different grant IDs (alongside the
  `thread` subtree key for the read grant).

Each written record ****MUST**** be accepted (`202` or `409`) by at least one
of the owner's remote endpoints before the wallet responds.

### Revocation Grants

For each session grant the wallet also writes a companion grant that lets the
delegate revoke that one grant, and nothing else:

```json
{
  "interface": "Records",
  "method": "Write",
  "module": "https://identity.foundation/dwn/permissions",
  "contextId": "bafyreig3v56ki2375j2s4m5u7u6n4f3q2v5w7x8y9z2a3b4c5d6e7f8g9h"
}
```

The companion grant is `delegated: true`, expires with the session, and has no
`connectSession`. The wallet sends it best-effort to the owner's remote
endpoints (awaiting delivery attempts but not requiring any endpoint to accept
it); a client makes sure of that itself before it relies on the grant (see
[Ending a Session](#ending-a-session)).

The response's `delegateGrants` lists the session grants and then the
companion grants. `sessionRevocations` holds one
`{ "grantId", "revocationGrantId" }` pair per session grant.

### Reference Timing

The reference wallet waits at most 10 seconds for a DID to resolve and for
each request to an endpoint, caps fan-out concurrency at 8, and gives the
entire session-grant delivery batch across all endpoints 20 seconds in total.
These are not requirements.

## Client Processing

### Checking the Response

For every response, after completing the envelope checks in
[Checking a Response](#checking-a-response), a client ****MUST**** verify that:

- the response matches the request type (`ConnectAuthenticationResponse` with
  `responseType: "authentication"` for `authenticate`; `ConnectResponse`
  without `responseType` for `connect` and `refresh`); and
- `authenticationProof` is present exactly when the request included
  `authentication` (verifying any requested proof per
  [Owner Authentication Proofs](#owner-authentication-proofs)).

For `connect` and `refresh` responses, before using anything in the response,
a client ****MUST**** also check that:

1. if it supplied a `delegateDid`, the response's `delegateDid` is that DID; and if it did not, the response contains `delegatePortableDid`, whose DID is then the delegate;
2. every grant in `delegateGrants` is from `providerDid` to the delegate;
3. every grant listed as a `revocationGrantId` in `sessionRevocations` has the scope `Records`/`Write` on `https://identity.foundation/dwn/permissions` with `contextId` equal to the paired `grantId`;
4. every other grant is within a scope the client requested: it has the same `interface` and `method` as a requested scope, and every property of that requested scope has the same value in the grant; and
5. if `permissionRequests` is non-empty, at least one such grant is present.

A response that fails a check ****MUST**** be rejected. For a rejected
`connect` or `refresh` response, the grants already exist on the owner's nodes
by then, so the client ****SHOULD**** tell the user to revoke the session in
their wallet.

An empty `permissionRequests` list allows zero grants; because of rule 5, a
non-empty `permissionRequests` list must include at least one scope (a
non-empty list containing only dependency modules with no scopes cannot
succeed).

### Using the Grants

A client stores the grants where its own node can find them, and invokes them
as the DWN specification defines: `delegated` grants by signing as the
delegate on the owner's behalf, and the `Modules`/`Query` grant by
`permissionGrantId`.

What a client may synchronize follows from its `Messages`/`Read` grants (see
the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev)): a grant with no
`module` allows everything, and a whole-module grant allows that module
(excluding `https://identity.foundation/dwn/permissions` and grants narrowed by
`modulePath` or `contextId`). Expired or revoked grants allow nothing.

A client groups grants into sessions by `connectSession.id`, and when multiple
complete sessions exist across the owner and delegate partitions it selects the
one with the latest `connectSession.createdAt` (tie-broken by the greatest
`connectSession.id`). It determines the session's state from its grants'
`dateExpires` (not `connectSession.expiresAt`), using `connectSession.createdAt`
only to compute the 10% `expiring-soon` window:

| State | Condition |
|---|---|
| `none` | No complete session exists |
| `revoked` | Any grant of the session has been revoked |
| `expired` | The earliest `dateExpires` among the session's grants has passed |
| `expiring-soon` | That time is near. By default: within one hour, or within 10% of the session's lifetime, whichever is less |
| `active` | Otherwise |

### Renewing a Session

To renew, a client sends a request with `requestType: "refresh"`, the
`delegateDid` it already has, and `expectedProviderDid` set to the owner DID.
The wallet processes it like a `connect` request for a supplied delegate, and
issues a new session to the same delegate. The client keeps its delegate
identity and adds the new grants. A session may be renewed before or after it
expires.

### Ending a Session

To disconnect, a client revokes each of its session grants by writing a
revocation record to the owner's node, as the delegate, under the companion
grant that `sessionRevocations` pairs with it. No wallet interaction is
needed. The DWN specification defines the revocation record and its effect.

Before writing a revocation, the client ****SHOULD**** send the companion
grant to the owner's endpoint itself, since the wallet's own delivery of it is
not guaranteed. A client ****SHOULD**** also remember revocations it could not
deliver, and retry them the next time it runs, so that a disconnect made
offline still takes effect.

## Transport Bindings

### Relay Transport

#### The Wallet URI

The application hands the request to the wallet as a [[ref:Wallet URI]]:

```
<wallet URI>#request_uri=<request_uri, percent-encoded>&encryption_key=<key, base64url>
```

- `<wallet URI>` is the address of the wallet: a web page, such as
  `https://wallet.example/connect/app`, or an application link, such as
  `enbox://connect`, which is what the reference client uses when it is given
  no other.
- `request_uri` is the value the relay returned when the request was stored.
- `encryption_key` is the 32-byte key that encrypts the request.

Both parameters are in the **fragment**. A browser never sends a fragment to
a server, so the key cannot end up in a web server's or a proxy's logs. A
wallet ****MUST**** read the parameters from the fragment only, and
****MUST**** ignore any of the same name in the query string. It
****MUST**** reject a key that does not decode to exactly 32 bytes.

A wallet URI shown as a QR code has to fit in one. The reference client draws
QR codes that hold at most 213 bytes, so wallet and relay URLs need to be
short.

An application that opens the wallet as a link in the same browser
****SHOULD**** open it in a new tab with `rel="noopener noreferrer"`, so that
its own page stays open to collect the response, and the wallet gets no
handle on it.

#### While Waiting

- **Keeping the request alive.** A request on the relay expires after
  `expires_in` seconds. Until a wallet has fetched it, an application that is
  still showing a QR code ****SHOULD**** store a fresh request before the old
  one expires, and show the new Wallet URI. The reference client does so two
  minutes before expiry.
- **Polling and pre-approval handshake.** The application polls
  `GET /connect/handshake/:state` and `GET /connect/token/:state.jwt` at a
  bounded interval until a response arrives or its session timeout elapses. A
  `404` on the handshake route means the relay lacks SAS support and the
  application ****MUST**** fail the handshake. Once `walletEpk` arrives, apply
  [Pre-Approval SAS Verification](#pre-approval-sas-verification) to show the 3
  [[ref:Verification Symbols]] and verify `apv`. If a non-`DENIED` response
  arrives before a handshake poll succeeds, the application ****MAY**** make
  one final `GET /connect/handshake/:state` lookup and ****MUST**** fail closed
  if no valid `walletEpk` is available.

### Same-Device Redirect Transport

On same-device mobile flows where popup windows cannot reliably communicate
across navigations, the application and wallet use the relay for ciphertext
delivery and a same-tab navigation with a fragment secret to bind the return.
Grants created over this transport record `connectSession.transport` as
`"relay"`.

**1. Preparing the request.** The application constructs a `ConnectRequest`
with `reply: { "mode": "redirect", "callbackUrl", "redirectUri" }`, seals it
with `alg: "dir"` and a 32-byte `requestKey`, and pushes it to
`POST /connect/par`. Before navigating to the [[ref:Wallet URI]], the
application retains only the ephemeral handshake context needed to validate
and decrypt the return (and to recompute `request_hash` when authenticating).
It ****MUST NOT**** store long-lived delegate private keys in temporary
redirect state, and ****MUST NOT**** poll `GET /connect/token/:state.jwt`
while navigated away.

**2. Wallet verification and return.** The wallet fetches and opens the
request from the relay, validates `reply.redirectUri` and `reply.callbackUrl`,
and rejects any pre-supplied `delegateDid` unless `requestType` is `"refresh"`.
The wallet ****MAY**** verify `redirectUri` against the application origin's
optional manifest (for an `https:` or loopback `http:` origin):

```
GET <app origin>/.well-known/enbox-app
```

```json
{ "redirectUris": ["https://notes.example/connect/return"] }
```

When fetching `/.well-known/enbox-app`, a wallet ****MUST NOT**** follow HTTP
redirects, ****MUST**** enforce a bounded body limit (at most 64 KiB) and at
most 32 entries in `redirectUris`, and ****MUST**** accept only entries that
pass `redirectUri` validation and match the exact queried origin.

After approval, the wallet generates a fresh non-zero 32-byte
`responseSecret`, seals the response with `responseKey` and `responseSecret`
(see [Redirect Response Secret](#redirect-response-secret)), POSTs the
ciphertext to `callbackUrl`, and navigates to:

```
<redirectUri>#enbox_state=<state>&enbox_key=<base64url(responseSecret)>
```

If the user refuses, the wallet navigates to:

```
<redirectUri>#enbox_state=<state>&enbox_error=denied
```

**3. Completing on return.** On return, the application:

1. ****MUST**** read `enbox_state`, `enbox_key`, and `enbox_error` from the
   URL **fragment** only (ignoring query parameters), requiring `enbox_state`
   and **exactly one** of `enbox_key` or `enbox_error=denied` (rejecting
   duplicate parameters, both, neither, any other `enbox_error` value, or an
   `enbox_key` that is not canonical non-zero 32-byte unpadded base64url).
2. ****MUST**** verify that the pending handshake has not expired under a
   bounded client policy, that the return URL matches the requested
   `redirectUri` origin and path with no query string, and that `enbox_state`
   matches the request's `state`.
3. ****SHOULD**** scrub the fragment from the URL and discard the temporary
   handshake state once those preconditions pass.
4. If `enbox_error` is `"denied"`, treats the request as denied without
   fetching the relay token.
5. Otherwise fetches `GET /connect/token/:state.jwt` once (and ****MAY****
   briefly retry transient `204`, `404`, `429`, or `5xx` responses), treats
   `DENIED` as denial, decrypts the response with `responsePrivateKey` and
   `enbox_key`, verifies it per [Checking a Response](#checking-a-response)
   and [Checking the Response](#checking-the-response), and sends a best-effort
   `POST /connect/complete`. For `"refresh"`, the application supplies its
   local delegate credentials matching `request.delegateDid`.

### Browser Popup `postMessage` Transport

The wallet's page for this transport is at
`https://<wallet origin>/dweb-connect`. Everything that passes between the two
windows is encrypted; there is no unencrypted fallback.

**Opening the popup.** The application opens the page directly in the handler
of the user's click, before doing anything asynchronous, or a popup blocker
will stop it. If the user closes the popup before the wallet has announced
itself, the exchange has failed. If they close it afterwards, the reference
client waits 1.5 seconds for a response that may already be on its way, and
then treats the request as denied. It waits at most 300 seconds overall.

**The five messages.**

1. Application to wallet (optional readiness ping, sent until `enbox-connect-loaded` arrives):
   ```json
   { "type": "enbox-connect-hello" }
   ```
   Posted only to the wallet's exact origin, never `*`. Lets the wallet
   discover the opener's browser-verified origin via `event.origin` when
   `document.referrer` is absent (for example under
   `Referrer-Policy: no-referrer`).
2. Wallet to application, when the wallet's page has loaded (and re-emitted if
   an `enbox-connect-hello` arrives from the verified opener before the
   request):
   ```json
   {
     "type": "enbox-connect-loaded",
     "walletEpk": {
       "kty": "OKP",
       "crv": "X25519",
       "x": "jZOuuZo39lnOAui2YmbmLXO9zLOjODQCBxKcJmbENBY"
     },
     "walletOrigin": "https://wallet.example"
   }
   ```
   `walletEpk` is a canonical X25519 public key the wallet has created for
   this exchange. The application ****MUST**** check that it is valid, and
   that `walletOrigin` is the origin of the page it opened.
3. Application to wallet:
   ```json
   {
     "type": "enbox-connect-request",
     "jwe": "eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiWEMyMFAiLCJ0eXAiOiJlbmJveC1jb25uZWN0LXJlcSIsImN0eSI6IkpXVCJ9..bm9uY2UyNGJ5dGVzMTIzNDU2Nzg5MDEy.Y2lwaGVydGV4dA.dGFnMTZieXRlczEyMzQ1Ng"
   }
   ```
   The request is encrypted to `walletEpk`, with `apv` set to `walletOrigin`
   (see [Deriving a Key with `ECDH-ES`](#deriving-a-key-with-ecdh-es)). Its
   `reply` is `{ "mode": "post_message" }`.
4. Wallet to application:
   ```json
   {
     "type": "enbox-connect-response",
     "payload": "eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiWEMyMFAiLCJ0eXAiOiJlbmJveC1jb25uZWN0LXJlcyIsImN0eSI6IkpXVCJ9..bm9uY2UyNGJ5dGVzMTIzNDU2Nzg5MDEy.Y2lwaGVydGV4dA.dGFnMTZieXRlczEyMzQ1Ng"
   }
   ```
   (When the user refuses the request, `payload` is the literal string `"DENIED"`.)
5. Application to wallet, as soon as it has opened and verified the response:
   ```json
   { "type": "enbox-connect-ack" }
   ```
   The wallet can then close its window. The reference wallet waits 5 seconds
   for this message.

**Knowing who is on the other side.** This transport uses no verification
symbols. What takes their place is that the browser tells each window the
origin of every message it receives, and delivers a posted message only to the
origin the sender names.

- Each side ****MUST**** post only to the specific origin of the other, never
  to `*`.
- Each side ****MUST**** ignore any message whose origin, or whose source
  window, is not the one it expects.
- The wallet establishes a verified non-opaque application origin from: (1)
  its own explicit configuration, (2) a cross-origin `document.referrer`, (3)
  the browser-verified `event.origin` of an `enbox-connect-hello` message
  whose `event.source` is the opener window (superseding a same-origin
  `document.referrer`), or (4) a same-origin `document.referrer` if no
  `enbox-connect-hello` arrives. If no valid non-opaque origin is established,
  the wallet ****MUST**** refuse to proceed. An application ****MUST NOT****
  open the popup with `noopener` or `noreferrer`, which severs the opener
  window reference.
- The wallet ****MUST**** check that the request's `apv` is its own origin,
  and that its `reply.mode` is `post_message`.

The application's origin, as the browser reports it, is what this
specification calls the *verified requester origin*. The wallet records it in
`connectSession.origin`, and requires it to match the audience of an
[[ref:Owner Authentication Proof]].

## Permission Model

A request lists each module the application needs, with the scopes it wants
there. For a module it will read and write, an application normally asks for:

```json
[
  { "interface": "Modules", "method": "Query", "module": "https://notes.example/modules/notes/v1" },
  { "interface": "Messages", "method": "Read", "module": "https://notes.example/modules/notes/v1" },
  { "interface": "Records", "method": "Read", "module": "https://notes.example/modules/notes/v1" },
  { "interface": "Records", "method": "Write", "module": "https://notes.example/modules/notes/v1" },
  { "interface": "Records", "method": "Delete", "module": "https://notes.example/modules/notes/v1" }
]
```

- `Modules`/`Query` lets the delegate read the installed definition.
- `Messages`/`Read` lets it synchronize the module.
- `Records`/`Read` covers querying, counting, and subscribing as well as
  reading. `Records`/`Query`, `Records`/`Subscribe`, and `Records`/`Count`
  cannot be requested and ****MUST**** be rejected by the wallet.
- `Modules`/`Configure` cannot be requested. The wallet installs modules
  itself.

A scope may be narrower than a whole module, with a `modulePath` or a
`contextId`, as the DWN specification allows.

When module A `uses` module B, listing module B with `permissionScopes: []`
instructs the wallet to install module B without issuing grants for it.
Delegated sync of module A, however, requires `Messages`/`Read` coverage
across transitive `uses` dependencies (see
[DWN Sync Protocol](https://dwn-sync-spec.pages.dev)). The application
****SHOULD**** therefore request `Messages`/`Read` (and any needed read scopes)
for module B, subject to wallet approval, or delegated sync for module A cannot
be established.

Which of the resulting grants are delegated is given under
[Session Grants](#session-grants-required).

## Security and Privacy Considerations

- **The relay is not trusted.** It holds only ciphertext, an ephemeral X25519
  public handshake key (deleted on completion), and two boolean status notes,
  for at most 600 seconds, and hands each request and response out once. A
  relay can withhold or delay messages, but cannot read or alter them.
- **The request key stays off the network.** It travels only in the fragment
  of the Wallet URI, which browsers do not send to servers.
- **The response is bound to its request.** It is encrypted to a key that
  exists only for this request, with the request's `state` mixed into the key
  derivation, and it must echo the request's `nonce`.
- **Pre-approval SAS binds pairing before grants exist.** Both sides derive 3
  symbols from `X25519(responseKey, walletEpk)` and the request transcript
  (`SHA-256(requestJwe)`, `state`, `nonce`, and both public keys). The wallet
  enforces a single-use 3-of-9 match before minting any grants and binds
  `walletEpk.x` into the response JWE's `apv` so an untrusted relay cannot
  split-view a different handshake key.
- **Same-device redirects bind the return via a fragment secret.** The
  256-bit `responseSecret` travels only in `#enbox_key` (never over HTTP or to
  the relay), `redirectUri` forbids query strings and fragments (preventing
  open-redirector chains and fragment reattachment), new redirect requests
  cannot pre-supply `delegateDid`, and wallets may verify `redirectUri`
  against `/.well-known/enbox-app` without following redirects.
- **Origins take the place of verification symbols in a browser.** Each side
  posts only to the other's exact origin and ignores messages from anywhere
  else, and a request is bound to the wallet's origin by `apv`.
- **Algorithms are fixed.** A recipient accepts exactly one `alg` and one
  `enc` for the envelope it expects, checks `typ` and `cty`, and rejects weak
  X25519 inputs. Signatures are always by `did:jwk`, so verifying one needs no
  network access.
- **What the application says about itself and its modules is unverified.** Its
  name, icon, and device details are shown to the user and recorded, within
  fixed size limits, as claims; any `moduleDefinition.metadata` is equally an
  unverified author claim, and an already-installed module keeps the owner's
  existing `metadata` unless the user approves replacing it. Only an origin the
  wallet learned by its own means is more than a claim.
- **An application cannot choose the user's encryption keys.** A request that
  supplies `$keyAgreement` is refused. The wallet derives every key from the
  owner's root key, and refuses to proceed where it finds an installed module
  with keys that are not the owner's.
- **An application can keep its delegate's keys to itself.** By supplying
  `delegateDid`, it receives grants, and keys wrapped to that DID, without the
  wallet ever holding the delegate's private keys.
- **A wallet's answer is checked.** An application rejects grants from anyone
  but the owner, to anyone but its delegate, or beyond what it asked for.
- **A delegate can end its own session, and nothing more.** Each revocation
  grant covers a single session grant.
- **Owner authentication is separate from delegation.** The proof is signed by
  the owner's own key, which never leaves the wallet. It is bound to the
  relying service's origin, to a single-use challenge, and to the exact
  request; it lives at most 300 seconds; and the relying service accepts each
  challenge once.

## Conformance Test Vectors

Deterministic JSON test vectors for Connect canonical JSON profile
`request_hash` digests, 5-part Compact JWE (`XC20P`) envelopes across Connect
channels, pre-approval ECDH SAS symbol derivation, and offline-verifiable
Owner Authentication Proofs live in
[`test-vectors/`](https://github.com/enboxorg/web5-connect-spec/tree/main/test-vectors).

## References

[DWN Specification](https://dwn-spec.pages.dev)
~ Enbox Decentralized Web Node Specification.

[DWN Transport Protocol Specification](https://dwn-transport-spec.pages.dev)
~ Enbox Decentralized Web Node Transport Protocol Specification.

[DWN Sync Protocol Specification](https://dwn-sync-spec.pages.dev)
~ Enbox Decentralized Web Node Sync Protocol Specification.

[[spec]]
