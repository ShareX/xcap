# Our patches on xcap

Base: upstream `master` at `8717bb3` (`v0.11.0` plus the Windows fix #313). Products build branch `sharex` at a
pinned commit: [ShareX-Canary](https://github.com/ShareX/ShareX-Canary) and
[ShareX-GPUI](https://github.com/ShareX/ShareX-GPUI). Check this list against the branch: `git log --no-merges 8717bb3..HEAD`.

| # | Where | What was wrong | Commit | Upstream |
|---|---|---|---|---|
| 1 | `src/linux/x11/capture.rs` | Every colour channel of every pixel was scaled with a 64-bit division, also at the usual 8 bits per channel, so X11 captures took about three times as long as in 0.10.1. | 04c3e4f | issue https://github.com/nashaofu/xcap/issues/314, pull request https://github.com/nashaofu/xcap/pull/315 |
| 2 | `src/linux/impl_window.rs`, `src/window.rs` | On Wayland compositors with a foreign-toplevel list (Sway), X11 windows lost their position, size and PID. | 8dc4962 | issue https://github.com/nashaofu/xcap/issues/316, pull request https://github.com/nashaofu/xcap/pull/317 |

Drop a row, and its branch from `sharex`, once an upstream release contains it. When no row is left, products go back to
the crates.io release.
