# zktls-demo

The Primus zkTLS demo includes several examples for different integration scenarios:

* [Test Example](https://github.com/primus-labs/zktls-demo/tree/main/test-example) — a simple example intended for local testing and learning.
* [Production Example](https://github.com/primus-labs/zktls-demo/tree/main/production-example) — a client/server example that demonstrates a production-oriented integration.
* [Backend Integration Example](https://github.com/primus-labs/zktls-demo/tree/main/core-sdk-example) — an example for integrating Primus zkTLS from a backend service.

## Test vs Production Example

### Test Example

Use the test example when you want to quickly try the Primus zkTLS flow during development. It runs as a simple frontend demo and is intended for testing and learning rather than deployment in a production environment.

The test example is configured with both the App ID and App Secret in the local environment. Because the App Secret is sensitive, this setup should only be used for local testing and should not be used as the architecture for a public production application.

### Production Example

Use the production example when building an application intended for deployment. It separates the integration into two parts:

* **Server** — stores the App ID and App Secret and handles the client's signature request.
* **Client** — uses the App ID to initiate the attestation flow without exposing the App Secret in frontend code.

This separation keeps sensitive credentials on the server and demonstrates the recommended client/server structure for production integrations.

### Which example should I use?

| Scenario | Recommended example |
| --- | --- |
| Learning or testing the zkTLS flow locally | Test Example |
| Building a deployable web application | Production Example |
| Integrating zkTLS directly from a backend service | Backend Integration Example |
