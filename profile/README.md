# GlobalPayTo Resolver

GlobalPayTo Resolver is an API-first payment resolution layer for turning a user-approved Cubid verified stamp into a one-time payment intent created by an authorized PayToDapp.

The MVP keeps a strict public/private split:

- [`globalpayto-site`](https://github.com/global-pay-to-resolver/globalpayto-site): public user-facing site and hosted authorization/setup/route-selection actions.
- [`globalpayto-sdk`](https://github.com/global-pay-to-resolver/globalpayto-sdk): public protocol contracts, SDK packages, provider helpers, examples, mocks, and test vectors.
- `globalpayto`: private resolver backend for Supabase schema/functions, Cubid validation, route selection, provider callbacks, audit logging, admin tooling, and deployment wiring.

The public repos intentionally avoid private resolver implementation details. Integrators should use the SDK and public docs as the contract surface.
