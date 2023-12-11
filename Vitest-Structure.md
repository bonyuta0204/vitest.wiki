# Key Concepts

<img width="725" alt="スクリーンショット 2023-12-11 23 01 11" src="https://github.com/bonyuta0204/vitest/assets/19663115/aafb86a4-3860-4e85-bbb0-ebac7e67aa9f">

[Link](https://app.diagrams.net/#G1x-nsN1RNxaozRsuPj1chYuIGTyDl8caJ)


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
- `run` methods in `packages/vitest/src/runtime/entry.ts` is called
- `startTests` methods in `packages/runner/src/run.ts` is called
- runner is an instance of `VitestTestRunner` which is defined in `packages/vitest/src/runtime/runners/test.ts`