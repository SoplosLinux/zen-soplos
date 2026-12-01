# zen-soplos — Zen kernel patchset for Soplos Linux

Rebase of the [zen-kernel/zen-kernel](https://github.com/zen-kernel/zen-kernel)
patchset (BMQ/PDS scheduler + assorted driver/filesystem/network tweaks),
kept building against current Soplos kernel point releases when upstream
hasn't published a matching release yet.

> Wired into **soplos-kernel-installer**: `core/downloader.py` tries this
> repo first (`_download_zen_soplos()`), and only falls back to zen-kernel's
> own GitHub releases when this repo has no patch that applies cleanly to
> the requested kernel version — verified with a dry-run apply before
> either source is accepted, not just a successful download.

---

## What this patchset is

It is **not** a small, focused patch like `bore-soplos` or `x3d-soplos`. The
upstream zen-kernel release bundles roughly 21,000 lines across 113 files:
the BMQ/PDS alternative CPU scheduler (`kernel/sched/alt_*.c`, a near-total
fork of `kernel/sched/core.c`), AMD/Intel GPU driver tweaks, TCP congestion
control additions (BBR3), a virtual SCSI HBA driver (`vhba`), cgroup/mm
changes, and various sysctl/Kconfig defaults. Soplos does not author or
maintain this code — only rebases it against newer point releases when
zen-kernel hasn't published one yet.

---

## Patch files

| File | Kernel versions | Base |
|------|-----------------|------|
| `patches/0001-zen-7.1.patch` | Linux 7.1.5 | zen-kernel `v7.1.4-zen1` release |
| `patches/0001-zen-7.2.patch` | Linux 7.2.x (whole line, see 1.1.7) | zen-kernel `v7.1.8-zen1` release |
| `patches/0001-zen-7.2.9.patch` | Linux 7.2.9 | zen-kernel `v7.1.8-zen1` rebase for Linux 7.2.9 |
| `patches/0001-zen-7.3.patch` | Linux 7.3.x (through 7.3.7) | 7.2.9 patch + Project C `prjc_v7.3-r0` scheduler (see below) |
| `patches/0001-zen-6.18.patch` | Linux 6.18 LTS (6.18.66) | zen-kernel `v6.18.13-zen1` release, rebased by a three-way merge |

No `v7.1.5-zen*` or `v7.2-zen*` release existed upstream at the time these
rebases were made — zen-kernel typically publishes within days of each
stable release; check upstream before assuming a rebase is still needed.

`soplos-kernel-installer` tries `0001-zen-{version}.patch` first (an exact
point-release file, if one exists — e.g. `0001-zen-7.2.9.patch`), then falls
back to `0001-zen-{major_minor}.patch` (the generic line-wide file, e.g.
`0001-zen-7.2.patch`), and only then to zen-kernel's own upstream releases.
Since 1.1.7 the generic file is hardened to survive point-release drift on
its own (see below) — a dedicated per-version file is no longer required
unless a point release introduces a conflict the generic file's zero-context
hunks can't absorb.

---

## Why this rebase exists (7.1.5)

Of ~700 hunks across 113 files in the `v7.1.4-zen1` release, only **2 hunks**
failed to apply against real Linux 7.1.5 sources:

1. **`Makefile`** — the `SUBLEVEL = 4` version-banner context line no longer
   matches (7.1.5's Makefile already says `SUBLEVEL = 5`, which is simply
   correct for that release). Not a real conflict — the actual payload of
   that hunk (`EXTRAVERSION`, `NAME`) applied fine on its own via normal
   offset tolerance. No manual fix was needed.

2. **`kernel/sched/alt_core.c`** (a copy-and-heavily-modify of
   `kernel/sched/core.c`) — one large hunk wholesale-replaces mainline's
   `sched_core_sysctls[]` / `sched_fork()` / `wake_up_new_task()` with
   BMQ/PDS's own versions. Between 7.1 and 7.1.5, upstream `core.c` gained
   one line inside `sched_fork()`'s `sched_reset_on_fork` branch:
   `p->timer_slack_ns = p->default_timer_slack_ns;`. That line sits inside
   the block BMQ discards entirely and replaces with its own fork-time
   logic (BMQ doesn't use policy/static_prio-based reset-on-fork), so it
   has **no functional relevance to BMQ/PDS** — it only needed to be added
   to the hunk's deletion list so `patch` could still locate and remove the
   whole superseded mainline block byte-for-byte.

**No BMQ/PDS scheduling logic was written, changed, or reinterpreted by
Soplos.** Both fixes are additions to *what upstream mainline already
changed*, applied to a block that gets replaced wholesale either way — not
new scheduler behavior.

Every other file/hunk is byte-identical to zen-kernel's release and applies
against 7.1.5 with plain line-offset only.

---

## Why this rebase exists (7.2)

A much bigger jump than 7.1→7.1.5: 7.2 is a new kernel line, not a point
release, and upstream added substantial new scheduler subsystems that
didn't exist in 7.1.8 — `CONFIG_SCHED_PROXY_EXEC` (priority inheritance via
task migration for blocked mutex owners), and expanded `CONFIG_SCHED_CORE`
/ `CONFIG_SCHED_CACHE` (LLC balancing) support.

A plain 2-way `patch` apply of `alt_core.c` (BMQ/PDS's ~8,000-line fork of
`core.c`) failed 11 of 58 hunks — over 5,000 rejected lines — not because of
genuine overlapping conflicts, but because the combined drift (BMQ's own
edits + mainline's independent changes) exceeds what a 2-way diff can
re-locate via context matching alone.

**Fix:** rebased with a real 3-way merge (`git merge-file`) instead —
BASE = `core.c` at v7.1.8, MINE = `alt_core.c` freshly derived from
zen-kernel's own v7.1.8-zen1 release patch (verified clean against that
base first), THEIRS = `core.c` at v7.2. This cut the real conflict surface
down to 21 individually-reviewed conflicts. Every single one followed the
same pattern already used throughout this file: mainline added or expanded
a CFS/EEVDF-only subsystem BMQ/PDS has never implemented, so BMQ/PDS's own
(unmodified) side was kept and mainline's new CFS-only content was
excluded — consistent with how `sched_core_sysctls[]` already excludes
`CONFIG_UCLAMP_TASK`/`CONFIG_NUMA_BALANCING` entries. **No BMQ/PDS
scheduling logic was written, changed, or reinterpreted.**

Six other files needed small hand-reconciliations (same category as the
7.1.5 fix — an anchor moved or a field was added nearby, Zen's own additions
unchanged): `Makefile` (version banner only), `init/init_task.c` (new
`.exec_state` field), `include/linux/sched.h` (task_struct fields repacked
into a u8 cluster), `kernel/sched/stats.h` (an internal struct renamed),
`kernel/sched/debug.c` (new LLC-balancing debugfs block, same `#ifndef
CONFIG_SCHED_ALT` guard as its neighbors), `include/linux/vtime.h`
(`static inline` → `static __always_inline`, no logic change). Two files
needed no changes at all — `block/bio.c` and `drivers/dma-buf/udmabuf.c`
turned out to already have Zen's exact intended change merged into
mainline independently between 7.1.8 and 7.2.

Full details, including the exact conflict-by-conflict reasoning, are in
the patch file's own commit message.

---

## Why this rebase exists (7.2.9)

Linux 7.2.9 introduced minor context drift in `kernel/Kconfig.preempt` (`SCHED_CLASS_EXT` gained `select GENERIC_ALLOCATOR`) and updated `SUBLEVEL = 9` in the top-level `Makefile`.

Additionally, upstream zen-kernel's official releases include `arch/x86/Makefile` changes for `CONFIG_X86_64_VERSION`, which conflict with Soplos Linux's ISA level selection patch (`0001-x86-64-isa-level-7.x.patch`).

**Fix:**
1. Re-aligned `SUBLEVEL = 9` in the top-level `Makefile` hunk.
2. Updated context matching for `SCHED_CLASS_EXT` in `kernel/Kconfig.preempt`.
3. Stripped the `arch/x86/Makefile` modification so that Soplos' ISA-level patch applies cleanly for V1, V2, V3, and V4 builds without collision.

---

## Why `0001-zen-7.2.patch` was hardened for the whole 7.2.x line (1.1.7)

`soplos-kernel-installer` tries the generic `0001-zen-7.2.patch` before
falling back to zen-kernel's own upstream releases, so it needs to keep
working across point releases on its own — not just at the exact 7.2.0 base
it was originally generated against. Linux 7.2.11 exposed three places where
the generic patch was still pinned to that exact base:

1. **`Makefile`** — the hunk included `SUBLEVEL = 0` as context, so it broke
   on every later point release. Fixed by shrinking the hunk to zero context
   around just the `EXTRAVERSION`/`NAME` lines it actually changes — their
   line numbers don't move across the 7.2.x line, only `SUBLEVEL`'s value
   does, and that line was never part of what this hunk needed to touch.
2. **`kernel/Kconfig.preempt`** — same problem, different cause: mainline
   inserted a new `select GENERIC_ALLOCATOR` line between the hunk's changed
   line and its trailing context at some point in the 7.2.x line. Fixed the
   same way, shrinking to zero context around the single `depends on` line
   that actually changes.
3. **`kernel/sched/alt_core.c`** — missing `rt_mutex_futex_pre_schedule()`
   and `rt_mutex_futex_post_schedule()`, which mainline's `core.c` already
   has but this patch's frozen copy never picked up. Without them the build
   gets past patching and compiling, and fails at the final link step
   instead (`undefined reference` in `kernel/locking/rtmutex_api.c`) — a much
   harder failure to diagnose than a patch-apply error, since everything
   up to that point looks fine. Added both functions, copied from the
   already-fixed `0001-zen-7.2.9.patch` (1.1.6).

All three fixes were already known and working in `0001-zen-7.2.9.patch` —
this just ports them into the generic file so they apply to any 7.2.x point
release, not only 7.2.9. Verified with a real (non-dry-run) `patch -p1`
apply against both pristine 7.2.9 and 7.2.11 sources: 0 errors, 0 rejects.

---

## Why this rebase exists (7.3)

No zen-kernel release and none of the 7.2 patches apply to 7.3, so the 7.3
BMQ/PDS kernels built before this patch came out without `CONFIG_SCHED_ALT`.

**The scheduler changed source.** zen-kernel's BMQ/PDS (`kernel/sched/alt_*`)
is its own older lineage: `alt_core.h`, `alt_sched.h` and `alt_topology.*`
differ by hundreds of lines from every Project C release from 7.1-r0 to
7.2-r1. Rather than a third 3-way merge of that code onto 7.3's reworked
scheduler core (7.2 needed five rounds of build fixes, see 1.1.1–1.1.5),
the 7.3 patch takes BMQ/PDS from Project C `prjc_v7.3-r0`, published by
BMQ/PDS's own author, which applies clean to v7.3.

Project C 7.3-r0 has bugs zen-kernel's code did not have, fixed here:

1. **PSI** — Project C disables `CONFIG_PSI` under `SCHED_ALT`, which
   removes `/proc/pressure` and breaks systemd-oomd. zen-kernel's PSI hooks
   were ported into Project C's `alt_core.c` (`enqueue_task`,
   `dequeue_task`, pending-task migration, wakeup migration, tick,
   `__schedule`, `sched_init`), plus `rq->psi_irq_time`.
2. **cpuset deadlock** — `cpuset_cancel_attach()` lost its
   `mutex_unlock(&cpuset_mutex)`.
3. **BMQ wakeup boost** — `sched_task_ttwu()` compared (`>`) instead of
   subtracting, so the sleep-time boost was always 0 or 1.
4. **debugfs** — `debugfs_sched` only declared inside `!SCHED_ALT` blocks
   (same fix as 1.1.4).
5. **schedutil** — 7.2's `limits_changed` in `ignore_dl_rate_limit()`.

Everything outside the scheduler is the 7.2.9 patch reconciled by hand
against 7.3: the TTM/dmem cgroup series is dropped (merged in mainline
7.3), the swap readahead tweak moved to `mm/swap_state.c` (`mm/swap.c` is
gone), and `workqueue.c`, `cpuset.c`, `debug.c`, `sysctl.c` and
`amdgpu_smu.c` were re-anchored on 7.3's new code. The `Makefile` hunk is
zero-context, so the same file covers the whole 7.3.x line. Full details
are in the patch header.

---

## Why this rebase exists (6.18 LTS)

The community asked for the Soplos kernels on the 6.18 long-term line. The
last zen-kernel release of that line is `v6.18.13-zen1`, and it applies to
6.18.13 only: against 6.18.62 it fails in 32 hunks.

The rebase is a three-way merge: 6.18.13 as the base, the zen-kernel patch
applied to it, and 6.18.62 as the target. The stable updates changed 60 of the
115 files the patch touches; 53 merged with no conflict and 7 (9 conflicts)
were resolved by hand. The two that are more than formatting:

- `include/net/tcp.h` — the stable tree used `BIT(2)` to `BIT(4)` for the
  AccECN congestion-control flags, where BBRv3 had `TCP_CONG_WANTS_CE_EVENTS`
  at `BIT(2)`. It moved to `BIT(5)`.
- `kernel/sched/syscalls.c` — the stable tree rewrote `set_user_nice()` with
  the `sched_change` scope. The `CONFIG_SCHED_ALT` body of zen-kernel is
  kept, the `#else` branch is the new body, and the new
  `__setscheduler_dl_pi()` sits inside the `!CONFIG_SCHED_ALT` guard.

The other five are in the header of the patch. Following 7.2.9 and 7.3, the
`arch/x86/Makefile` hunk is not carried, so the x86-64 ISA level patch applies
after it, and the `Makefile` hunk is zero-context and does not touch
`SUBLEVEL`.

A 6.18 point release moves the files under the patch: when 6.18.62 is left
behind, check with `--dry-run` before assuming the file still applies.

---

## Status

- **6.18 LTS (6.18.66):** verified with `patch -p1 --batch --forward --dry-run`
  against the kernel.org `v6.18.66` tarball (no rejects; `net/ipv4/tcp.c`
  updated for `tp->rcv_collapse_credit = 0;`, see CHANGELOG 1.3.2). The x86-64
  ISA level patch applies after it. The scheduler (`alt_core.c`) was brought up
  to date with the scheduler API of 6.18.62 after the first compile failed (see
  CHANGELOG 1.3.1). **Not yet compiled completely or boot-tested:** the merge
  of the BBRv3 code with the AccECN of the stable tree has to be compiled
  before it is trusted.
- **7.1.5:** verified with `patch -p1 --dry-run` (all 113 files clean, no
  fuzz, no rejects), **compiled and boot-tested on real hardware** —
  `CONFIG_SCHED_ALT`/`CONFIG_SCHED_PDS` confirmed active at runtime, not
  just compiled in.
- **7.2:** verified with `patch -p1 --dry-run` (all 107 files clean, no
  fuzz, no rejects), **compiled, packaged, and boot-tested** — published as
  `linux-soplos-zen-v1` through `v4` (7.2.5) in the stable repository,
  following the same validation process as every other kernel variant
  before release.
- **7.2.9:** verified with `patch -p1 --dry-run` (all 113 files 100% clean, 0
  rejects) against official Linux 7.2.9 sources. Stripped `arch/x86/Makefile`
  hunk to prevent ISA level (V2/V3/V4) build conflicts.
- **7.3 (7.3.7):** verified with `patch -p1 --batch --forward --dry-run`
  against the kernel.org `v7.3.7` sources (no rejects; `sched.h`, `syscalls.c`,
  and `tcp.c` updated for 7.3.7 drift, see CHANGELOG 1.3.2). **Not yet compiled
  or boot-tested on 7.3.7.**
- The GPU driver hunks (`amdgpu`, `i915`, `ttm`) and TCP/BBR3 hunks were not
  individually reviewed beyond the automated apply check — they touch
  subsystems unrelated to the scheduler and were not the reason either
  rebase was needed.
- The 7.2 rebase went through a substantially more invasive reconciliation
  (3-way merge, 21 manually-reviewed conflicts) than 7.1.5 did (1 line
  addition), which is exactly why it needed four extra fixes after the
  initial merge that 7.1.5 didn't (see CHANGELOG 1.1.1–1.1.5).

This patchset also conflicts with BORE and RT by design (BMQ/PDS replaces
CFS entirely) — same mutual-exclusion rule `soplos-kernel-installer`'s patch
selector already enforces.

---

## Applying the patch manually

```bash
cd /path/to/linux-7.1.5
patch -p1 < /path/to/patches/0001-zen-7.1.patch

# or, for 7.2:
cd /path/to/linux-7.2
patch -p1 < /path/to/patches/0001-zen-7.2.patch

# or, for 7.2.9:
cd /path/to/linux-7.2.9
patch -p1 < /path/to/patches/0001-zen-7.2.9.patch

# or, for 7.3.x:
cd /path/to/linux-7.3
patch -p1 < /path/to/patches/0001-zen-7.3.patch
```

---

## License

GPL-2.0 (inherited from the Linux kernel and zen-kernel's original patchset).
