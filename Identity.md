# Identity Service

The Identity Service is responsible for:
* Verification
* OAuth2 Authentication
* Account API

## Verification
The user verification is handled similar to WhatsApp via an SMS code.

### API

**Start Challenge**

| URL                     | Method | Params              | Success | Error       |
|-------------------------|--------|---------------------|---------|-------------|
| /verification/challenge | POST   | challengeDto (json) | OK      | Bad Request |
