---
name: arcubase
description: Develop and verify TypeScript backends with Arcubase. Use when creating, changing, debugging, or deploying an Arcubase project.
---

# Arcubase

Work in the application root, the directory that contains `package.json`. Use its absolute path as `projectDir` for every `status` and `docs` call to the Arcubase developer MCP.

1. If `arcubase` is not installed, install it in the application root with `npm install arcubase`.
2. Start the local development server with `npx arcubase dev` and keep it running.
3. Call the `status` tool with `projectDir`. Copy `availableDeployments[0].deploymentSelector` from the result.
4. Before writing Arcubase code, call the `docs` tool with `projectDir` and a short description of the task as `query`. Follow the returned guidance.
5. Verify the result with the Arcubase MCP tools, such as `functionSpec`, `run`, `tables`, `data`, and `logs`, passing the `deploymentSelector` from `status`.

To deploy to Arcubase Cloud, call `docs` with `query` set to `mcp`, follow its Cloud deployment steps, and ask the user to confirm before deploying.
