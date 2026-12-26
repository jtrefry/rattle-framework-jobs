<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-jobs: Work to do later. Kept until it is done. The picture is of Lanternlight, an olive rattlesnake by a marsh full of fireflies.">
</p>

<h1 align="center">rattle-jobs</h1>

<p align="center">
  <b>Background jobs for <a href="https://github.com/anthropics/rattle">Rattle</a>, kept with your app's own records.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Some work can wait until after the answer: sending an email, making a report, trying again in an hour. A job is saved together with the records that it is about, so there is never one without the other. There is no queue server to run.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use std::io;

use json::{FromJson, ToJson};
use store::{Folder, Storage, Store};

#[derive(FromJson, ToJson)]
pub struct Order {
    paid: bool,
}

/// Save the order and its job together. There is never one without the other.
pub fn order<S: Storage>(store: &Store<S>, id: &str, now: u64) -> io::Result<()> {
    let key = Folder::root().folder("orders")?.key(id)?;
    store.change(|change| {
        jobs::add(change, now, "take-payment", id)?;
        change.put(&key, &Order { paid: false })
    })
}

/// Do the next job that is due. If this worker dies, the job comes back in a minute.
pub fn work<S: Storage>(store: &Store<S>, now: u64) -> io::Result<bool> {
    let Some(job) = jobs::take(store, now, 60)? else { return Ok(false) };
    let key = Folder::root().folder("orders")?.key(&job.work.body)?;
    store.change(|change| {
        if jobs::finish(change, &job)? {
            change.put(&key, &Order { paid: true })?;
        }
        Ok(true)
    })
}
```

`finish` goes in the same change as the result, so the result is saved once, even if two workers did the work.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `add` | A job for now or for later, in the same change as your records |
| `take` | The next job that is due. If its worker dies, the job comes back |
| `finish`, `later` | Done, or try again at another time |

Work outside the store can happen twice. If a worker sends an email and dies before it says so, the next worker sends it again.

## Until it is here

No library here does this yet.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game does not use this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on `rattle-store`, `rattle-json`, `rattle-base`. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

The snake at the top is Lanternlight. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
