# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: work to do later, kept in the app's store. Anything else belongs in another library.
- It may be built on `rattle-framework-store`, `rattle-framework-json`, `rattle-framework-base`, and nothing else. It must not know where the records are.
- A job must never be lost: each function that removes one from its place puts it in another, or is the one that ends it.
- **One bad record must never stop the others.** Move it to a list where a person can find it, such as the one that `unreadable` shows, and go on. A test puts one in front of a good job, and one that is not even JSON.
- `next_try` in `src/tries.rt` is proved to count each try once and to stop at 10. If you change the number, change its contract too.
- `README.md` shows `examples/orders.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
