# LawgiSkill plugin for Google Antigravity

LawgiSkill connects Antigravity agents to the official legal sources and company registers of
Belgium, France, Luxembourg and the European Union. Every answer carries the reference and a link
to the official publication, so it can be checked.

## What it covers

- **Companies**: Belgian KBO/BCE and National Bank annual accounts, French Sirene, INPI and BODACC,
  Luxembourg RCS and annual accounts.
- **Legislation**: Belgian Official Gazette, Legifrance codes, Legilux and Memorial, EUR-Lex.
- **Case law**: JuPortal, Belgian Constitutional Court, Cour de cassation, Conseil d'Etat,
  Luxembourg courts, Court of Justice of the EU.
- **Tax doctrine**: Fisconet (BE), BOFiP (FR).
- **Data protection**: Belgian DPA and CNIL decisions.
- **Calculators**: statutory and tax interest (BE, FR, LU), severance pay, personal injury (BE).

All tools are read-only.

## Install

```
agy plugin install https://github.com/MaitreJV/lawgiskill-antigravity-plugin
```

The plugin adds one remote MCP server, `https://connect.lawgi.tech/mcp` (Streamable HTTP).
On first use, Antigravity opens the LawgiSkill sign-in page (OAuth 2.1 with PKCE). Sign in with a
LawgiSkill account: a one-time sign-in link is sent to your e-mail address. A free allowance opens
at the first sign-in; paid plans are described at https://lawgi.tech/en/.

Without the plugin, you can also add the server to `mcp_config.json` yourself:

```json
{ "mcpServers": { "lawgiskill": { "serverUrl": "https://connect.lawgi.tech/mcp" } } }
```

## Documentation and support

- Documentation: https://lawgi.tech/en/connector/
- Support: hello@lawgi.tech

LawgiSkill is a research aid and does not provide legal advice.

Publisher: Online Solution Attorney SRL (LawgiSkill), Brussels, Belgium.

## License

Plugin files: Apache License 2.0 (see `LICENSE`). As section 6 of that license states, it grants
no right to use the LawgiSkill name or logo; all rights reserved.
