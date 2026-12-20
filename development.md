# Local development

Requires Node.js 20+. Clone the repositories beside one another.

```sh
git clone https://github.com/buildnesoma/core.git
git clone https://github.com/buildnesoma/sdk.git
git clone https://github.com/buildnesoma/mcp.git
git clone https://github.com/buildnesoma/contracts.git
```

Run Core:

```sh
cd core
npm test
npm run example
npm run run
cd ..
```

Run SDK and MCP:

```sh
cd sdk
npm install
npm test
npm run example
cd ../mcp
npm install
npm test
cd ..
```

SDK and MCP depend on the sibling Core directory. Neither is published to npm. MCP provides three read-only graph tools, using the official MCP SDK.

Run the contract checks:

```sh
cd contracts
npm install
npm run compile
npm test
```

This deploys only to an ephemeral local EVM for testing, not to a public network. No wallet credentials or RPC secrets are needed for any example. Never use real funds in a development test.
