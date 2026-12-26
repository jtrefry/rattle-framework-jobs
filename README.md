<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-jobs: Work to do later. Kept until it is done. The picture is of Lanternlight, an olive rattlesnake by a marsh full of fireflies.">
</p>

<h1 align="center">rattle-jobs</h1>

<p align="center">
  <b>Background jobs for <a href="https://github.com/anthropics/rattle">Rattle</a>, kept with your app's own records.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-jobs/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-jobs/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-happens-when-a-job-fails">When a job fails</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Some work can wait until after the answer: sending an email, making a report, trying again in an hour. A job is saved together with the records that it is about, so there is never one without the other. There is no queue server to run.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::io;
use std::process::ExitCode;

use base::{print, unix_time};
use json::{FromJson, ToJson};
use store::{Folder, Memory, Storage, Store};

#[derive(FromJson, ToJson)]
struct Order {
    paid: bool,
}

/// Save the order and its job together. There is never one without the other.
fn order<S: Storage>(store: &Store<S>, id: &str, now: u64) -> io::Result<()> {
    let key = Folder::root().folder("orders")?.key(id)?;
    store.change(|change| {
        jobs::add(change, now, "take-payment", id)?;
        change.put(&key, &Order { paid: false })
    })
}

/// Do the next job that is due, and say whether there was one. If this worker
/// dies, the job comes back in a minute.
fn work<S: Storage>(store: &Store<S>, now: u64) -> io::Result<bool> {
    let Some(job) = jobs::take(store, now, 60)? else {
        return Ok(false);
    };
    let key = Folder::root().folder("orders")?.key(&job.work.body)?;
    // Take the payment here.
    store.change(|change| {
        if jobs::finish(change, &job)? {
            change.put(&key, &Order { paid: true })?;
        }
        Ok(true)
    })
}

fn run() -> io::Result<()> {
    let store = Store::new(Memory::new());
    let now = unix_time().as_secs();
    for id in ["first", "second"] {
        order(&store, id, now)?;
    }
    while work(&store, now)? {}
    for (id, order) in store.list::<Order>(&Folder::root().folder("orders")?, "", 10)? {
        print(&format!("{id}: {}\n", if order.paid { "paid" } else { "not paid" }));
    }
    Ok(())
}

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(_) => ExitCode::FAILURE,
    }
}
```

`finish` goes in the same change as the result, so the result is saved once, even if two workers did the work. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `add` | A job for now or for later, in the same change as your records |
| `take` | The next job that is due, for as many seconds as you give the worker |
| `finish` | Done. Goes in the same change as the result |
| `later` | Give it back, to do at another time |
| `fail` | Put it aside now, because no other try can help |
| `failed`, `again`, `drop_failed` | See the jobs that were put aside, and try them again or remove them |

A worker is a loop around `take` in a thread of your app, with a short pause when there is nothing to do. You can have many, in several programs too, if the storage allows it: [rattle-store-postgres](https://github.com/jtrefry/rattle-store-postgres) does.

## What happens when a job fails

- **The worker dies, or takes too long:** the job is due again when its time is up.
- **It fails each time:** after 10 tries it is put aside, so that it does not go on for ever. `failed` lists those jobs. Look at them now and then.
- **It worked, but its worker was late:** `finish` answers `false`, because somebody else may have the job. Then save nothing.

**Work outside the store can happen twice.** If a worker sends an email and dies before it says so, the next one sends it again. Many services take an id with a request, so that they can tell: give them `work.id`.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add jobs
```

In any other, add this to `MODULE.bazel`, and `@rattle_jobs//:jobs` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_jobs")
local_path_override(
    module_name = "rattle_jobs",
    path = "../rattle-jobs",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-json` and `rattle-store` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game does not use this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **There is no order between jobs that are due.** If one must come after another, let the first add the second.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on [rattle-store](https://github.com/jtrefry/rattle-store), [rattle-json](https://github.com/jtrefry/rattle-json) and [rattle-base](https://github.com/jtrefry/rattle-base). [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Lanternlight. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
