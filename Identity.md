# Identity Service

The Identity Service is responsible for:
* Verification
* OAuth2 Authentication
* Account API

## Verification
The user verification is handled similar to WhatsApp via an SMS code.
Activating the challenge will send a SMS to the user provided phone number which contains a server side generated security key which can be used on the resolve endpoint. On success the client can start requesting OAuth tokens.

### API

| URL                     | Method | Params              | Success | Error       |
|-------------------------|--------|---------------------|---------|-------------|
| /verification/challenge | POST   | challengeDto (json) | OK      | Bad Request |
| /verification/resolve   | POST   | resolveDto (json)   | OK       | Bad Request |

## Authorization

Authorization is handled by the OpenIdDict Server component on a OAuth2 ClientCredentials basis.
Furthermore the Data protection keys are stored on Azure Blob storage so that other services can decode the OAuth2 Bearer tokens on the request http/owin pipeline.

### API

| URL                     | Method | Params              | Success         | Error       |
|-------------------------|--------|---------------------|-----------------|-------------|
| /connect/token          | POST   | requestDto (json)   | OKResult (json) | Bad Request |

## Account

The Account endpoint offers all basic methods to retrieve a clients user information and change properties like the status message.

### API

| URL               | Method | Params   | Success         | Error       |
|-------------------|--------|----------|-----------------|-------------|
| /account/         | GET    | .        | OKResult (json) | Status 500  |