# Hermes Lovable OAuth client metadata

Public, non-secret OAuth Client ID Metadata Document for Jimmy AI OS Hermes Agent.

- Client document: `https://jimmy-beep-coder.github.io/hermes-lovable-oauth-client/client-metadata.json`
- OAuth flow: authorization code with PKCE
- Client type: public (`token_endpoint_auth_method: none`)
- Callback: fixed loopback listener on `127.0.0.1:8765`
- Scope: Lovable's MCP-required project and workspace access as advertised by its OAuth challenge

No token, client secret, API key, cookie, or credential belongs in this repository.
