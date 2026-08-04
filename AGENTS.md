# AGENTS.md

## Cursor Cloud specific instructions

- Current state: this repository is an empty scaffold. The only source file is `README.md`; there is no `package.json`, lockfile, application code, services, or tests yet. The README (`test create package`) and repo name indicate the intent is to become a React Native npm package named `react-native-nghia-test`, but that work has not started.
- Because there is no application code, there is nothing to lint, test, build, or run yet. Do not fabricate services or a "hello world" flow — there is no runnable product until source and a `package.json` are added.
- Tooling available on the VM: Node.js and npm are preinstalled (Node `v22.14.0`, npm `10.9.7` at setup time).
- Update script rationale: the startup update script is guarded (`if [ -f package.json ]; then npm ci || npm install; fi`) so it is a safe no-op while the repo is empty and will begin installing dependencies automatically once a `package.json` (and lockfile) are committed. When the package is scaffolded, revisit this file and document the real dev/build/test/run commands here.
