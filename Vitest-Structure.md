# Key Concepts

## Runner


## Pool


## Executor



# Code execution step

- actual process is started by `startVitest` in `packages/vitest/src/node/cli-api.ts`
- start method in `packages/vitest/src/node/core.ts` is called
- `runFiles` in `packages/vitest/src/node/core.ts` is called
- `runTests` in `packages/vitest/src/node/pool.ts`