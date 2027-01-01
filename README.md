<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-jobs: Background jobs that are not lost in a restart. The picture is of Lanternlight, an olive rattlesnake by a marsh full of fireflies.">
</p>

<h1 align="center">rattle-framework-jobs</h1>

<p align="center">
  <b>Background jobs for <a href="https://github.com/anthropics/rattle">Rattle</a>, saved together with your app's data.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-jobs/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-jobs/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

A job is a piece of work that your app does later, such as sending an email or creating a report. Your app saves the job as a record in its [rattle-framework-store](https://github.com/jtrefry/rattle-framework-store), together with the data that the job is about. A worker, which is a thread in your app, picks up jobs and does them.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

A visitor should not have to wait while your app sends an email. But if you simply start the work in the background, it is lost when the server restarts.

Saving the job in the same change as your data solves this. If the order is saved, the email job is saved too. If the order is not saved, there is no job. It also means that you do not have to run a separate queue server.

## An example

This program saves two orders, each with a job to take the payment. A worker then does the jobs and marks the orders as paid.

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

Call `finish` in the same change that saves the result. Then the result is saved only once, even if two workers did the same job. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `add` | Adds a job, to be done now or later. Call it in the same change as your own records |
| `take` | Takes the next job that is due. You say how many seconds the worker may need |
| `finish` | Marks the job as done. Call it in the same change as the result |
| `later` | Puts the job back, to be tried at another time |
| `fail` | Gives up on the job, because trying again would not help |
| `failed`, `again`, `drop_failed` | Lists the jobs that failed, tries one again, or deletes one |
| `unreadable` | Lists the records that stood among the jobs but are not jobs, with their text |

A worker is a loop that calls `take`, does the job, and waits a moment when there is nothing to do. You can run several workers. With [rattle-framework-store-postgres](https://github.com/jtrefry/rattle-framework-store-postgres) they can be on different servers.

## What happens when a job fails

- **The worker crashes or takes too long:** when its time is up, the job becomes available again and another worker can take it.
- **The job fails every time:** after 10 tries it is moved to a list of failed jobs, so it does not run forever. Check `failed` now and then.
- **A record among the jobs is not a job:** `take` moves it out of the way, so the other jobs still run. It can even be text that is not valid JSON. This happens only if something other than `add` wrote it, or if the storage was damaged. Check `unreadable` if you suspect that.
- **The worker finishes too late:** `finish` returns `false`, because another worker may already have the job. In that case, do not save the result.

**Work outside the store can happen twice.** For example, a worker could send an email and crash before it calls `finish`. The next worker would then send the email again. Many online services accept an ID with each request so that they can ignore duplicates. Use `work.id` for that.

## How do I add this library to my app?

You can add this library with the rattle-framework script, or you can clone it yourself. An app that you created with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) uses the script. An app that you set up by hand lists this library in Bazel.

### How do I add it with the script?

The script adds this library, and any other libraries that it needs. If you created your app with rattle-framework, run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add jobs
```

### How do I add a clone by hand?

The Bazel module for this library is named `rattle_framework_jobs`. Put a clone of the library next to your app, at `../rattle-framework-jobs`. Then add this to `MODULE.bazel`, and add `@rattle_framework_jobs//:jobs` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_jobs")
local_path_override(
    module_name = "rattle_framework_jobs",
    path = "../rattle-framework-jobs",
)
```

This library also needs `rattle-framework-base`, `rattle-framework-json`, and `rattle-framework-store`. Add those libraries in the same way.

### Where are the shared clone and registry instructions?

A hand-built app can clone this library, or it can get a listed library from the unofficial community registry. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for both of those paths.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game does not use this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that a job is never started more than 10 times before it is put aside, and that each try counts once. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Lanternlight. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
