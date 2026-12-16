# Input to ADR 3: AI model availability in Canada (16 Dec 2026)
- Canada East: no models available.
- Canada Central: no regional Standard for any model. Regional ProvisionedManaged only for gpt-4o, gpt-4o-mini, gpt-4.1, gpt-5.2. Embeddings are Global Standard only.
- Claude: not returned by az cognitiveservices model list in canadacentral or eastus2; check the Foundry catalog in week 4.
- Consequence: keeping Protected B inference in Canada needs provisioned capacity or self-hosting.
