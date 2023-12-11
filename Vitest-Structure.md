# Key Concepts

## Runner


## Pool
- the environment to run tests in 
- defined pools are..
  - forks
  - threads
  - browser
  - vmThreads
  - typescript
- In the default setup, threads pools are used.


## Executor



# Code execution step

- actual process is started by `startVitest` in `packages/vitest/src/node/cli-api.ts`
- start method in `packages/vitest/src/node/core.ts` is called
- `runFiles` in `packages/vitest/src/node/core.ts` is called
- `runTests` in `packages/vitest/src/node/pool.ts`
- `runFiles` in `packages/vitest/src/node/pools/threads.ts` (when threads)
- create new worker process using [tinypool](https://github.com/tinylibs/tinypool)
- the worker's code is `packages/vitest/dist/worker.js`
  - original source code is `packages/vitest/src/runtime/worker.ts` 