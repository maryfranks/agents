# Bun Package Manager & Runtime Rules

- Always use Bun (`bun install`, `bun run <script>`, `bunx <binary>`). Never invoke `npm`, `npx`, `yarn`, or `pnpm`.
- When adding or updating dependencies, determine exact target versions upfront, edit `package.json` once, and run `bun install` once. Never use `bun add` or repeatedly re-edit `package.json`.
- Always commit `bun.lock` alongside any `package.json` modifications.
