*Read this page in [日本語](External-Access-JA)*

# External Network Access
Tailormade communicates with external servers strictly in the following cases:

## Mojang API
To retrieve the "Original Designer" information for patterns, the MOD accesses Mojang's public API (URL: `https://sessionserver.mojang.com`).

In this process, the request includes the original designer's UUID, and the response contains the publicly available player profile data (username) associated with that UUID.

All exchanged data consists strictly of publicly available information. Confidential details such as passwords or authentication tokens are never included in either the requests or the responses.