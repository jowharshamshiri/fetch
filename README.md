# fetch

Downloads a file or an archive in a build script, and refuses any but the one with the right SHA-256.

A build script is the `build.rt` beside a [Rattle](https://rattlerack.com) crate's `rack.toml`: a program that runs before the crate is compiled. With `fetch`, it can use
files that are too large to lie in the crate, or that somebody else publishes.

```sh
rack add --build fetch
```

`build.rt`:

```rust
#![dialect(Rust)]
use std::{env, fs};

fn main() {
    let sources = fetch::unpacked("https://zlib.net/fossils/zlib-1.3.1.tar.gz", "9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23");
    fs::copy(format!("{sources}/zlib-1.3.1/LICENSE"), format!("{}/zlib-license.txt", env::var("OUT_DIR").unwrap())).unwrap();
    println!("cargo::rerun-if-changed=build.rt");
}
```

**Nothing of a download is unpacked or given to the script before its SHA-256 is right.** With another, the build stops and names both.

| To | Write | It gives |
|---|---|---|
| download a file | `fetch::file(url, sha256)` | its path |
| download an archive and unpack it | `fetch::unpacked(url, sha256)` | the folder with what it holds |
| go on after a failure | `fetch::try_file`, `fetch::try_unpacked` | the same, or why not |

An archive is a `.tar`, `.tar.gz`, `.tgz`, `.tar.xz`, `.txz`, `.tar.bz2` or `.tar.zst`, by the name at the end of its address. An address starts with `https://`, and may lead
on to another that does. To learn the SHA-256 of a file that you trust, run `sha256sum FILE`, or `shasum -a 256 FILE` on a Mac.

Whoever builds the crate needs `curl`, and for an archive `tar` and what it unpacks with, such as `xz`. Say so in your README.

## What it keeps

It keeps a download beside the script's `OUT_DIR`, so a later build needs no network. Each time that the script runs, it compares the kept file again, downloads it anew if
it was changed, and unpacks an archive anew. What you change in the unpacked folder is gone at the next run.

- `rack cache list` counts the downloads with the rest of what rack keeps for the project.
- `rack uninstall` does not remove them: run `rack cache prune --here` in the project's folder.
- When your script names a newer file, the older one stays until you run that too.

| Variable | What it does |
|---|---|
| `FETCH_DIR` | a folder to keep downloads in instead, which several projects can share. Archives are still unpacked beside `OUT_DIR`. rack does not list or clear this folder |
| `FETCH_OFFLINE` | `1`: nothing is downloaded, and a file that is not kept is an error |

The script runs again when one of the two changes: `fetch` prints the lines for that. A script that prints such a line runs no more for every change in the crate, so print one
for each file that yours reads, `build.rt` too.

## What is proved

That the crate itself has no undefined behaviour. That the digest is compared is tested, not proved, and `curl`, `tar`, and `sha256sum` or `shasum` are taken on trust. A build script
runs with your rights, outside rack's sandbox, and so does all that it starts.
