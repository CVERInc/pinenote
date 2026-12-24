# Stability: how the tablet died, September and December 2026

Part of [pinenote](../README.md).

The persistent journal held six boots when this was read (2026-09-16). Of the five that had
ended, four did not end cleanly. They fail in three distinct ways, and two of them start at
the same instant: waking from suspend. What follows is what the journal shows; anything it
does not show is marked as a guess.

| Boot | Ran | Ended |
|---|---|---|
| 09-10 14:56 → 09-12 13:16 | 46h, 15 suspends | kernel oops on wake (1) |
| 09-12 13:17 → 09-13 14:14 | 25h, 10 suspends | kernel oops on wake (1) |
| 09-13 14:15 → 09-14 13:38 | 23h, 7 suspends | clean reboot |
| 09-14 13:42 → 09-15 22:47 | 33h, 3 suspends / 2 resumes | log stops at `PM: suspend entry` |
| 09-15 22:57 → 09-15 23:35 | 38min, 1 suspend | interrupt storm, then silence (2) |

## 1. The EBC driver cannot get 4 MB on wake, and its error path dereferences NULL

Both oopses are byte-for-byte the same sequence, within one second of `PM: suspend exit`:

```
KMS thread: page allocation failure: order:10, mode:0x40cc1(GFP_KERNEL|GFP_DMA|__GFP_COMP)
 rockchip_ebc_crtc_atomic_check+0x12c/0x2a0 [rockchip_ebc]
 ...
EBC: rockchip_ebc_ctx_free
Unable to handle kernel NULL pointer dereference at virtual address 0000000000000000
```

`order:10` is 1024 contiguous pages. Free memory was 40 MB and 61 MB, but the buddy lists at
the moment of failure had nothing at 4096 kB and at most one block at 2048 kB: after a day or
two of uptime the DMA zone is too fragmented to hand out one 4 MB block, even with plenty
free. The allocation failing is survivable; `rockchip_ebc_ctx_free` on the failure path is
what takes the tablet down. The 2026-09-10 idle-lock resets in [`docs/lock.md`](lock.md) also
stopped at `rockchip_ebc_ctx_release`, so they are probably the same bug reached by a different
route (the panel blanking and re-lighting). The 09-15 22:47 boot that stops at suspend entry
fits the same shape, but left nothing to prove it.

Driver version: `6.12.11-pinenote-202501281646-00249-g211ba27556cc`.

## 2. The accelerometer's interrupt storms after wake

Every boot with a suspend also has a flood of

```
st_sensors_irq_thread: 78 returning IRQ_NONE (0/0/3/10) sc7a20-trigger
```

and the first flood of each boot starts within a second of a resume (later floods in the same
boot need not): 1,300 to 38,000 lines per boot, peaking at 34,000 in one minute. It ends one
of two ways. On three boots the kernel gave up on the line (`irq 78: nobody cared`; 77 on one
of them) and disabled it, which quietly leaves autorotate dead until the next
boot. On 09-15 at 23:35 the machine went first: `/dev/kmsg buffer overrun`, a short power-key
press, and no further log.

`iio-sensor-proxy-resume.service` (autorotate, 2026-09-09) restarts the proxy on every resume,
and the storm often starts in the same second the proxy does, but not always: on 09-13 18:27:58
it starts on the resume line itself. The journal does not reach back before 09-10, so there is
no before-and-after for the accelerometer wiring.

**Changed on 2026-12-24.** Reproduced with four RTC-woken suspends in a row: the storm began on
the first wake, 24,000 lines in 70 seconds. The IRQ thread prints each one to the serial
console, so CPU 0 did nothing else: Wi-Fi commands timed out (`-110`), RCU reported a CPU
stalled for 21 s, and the second suspend failed.
[`81-sensor-pinenote-poll.rules`](../setup/udev/81-sensor-pinenote-poll.rules) makes
iio-sensor-proxy poll the chip, so the interrupt is never armed. The same four suspends then
gave 4 interrupts, no stall and no timeout, with the orientation still reported after each wake.
Arming the interrupt by hand first counted 32 in 3 s, so the line itself was live.

## 3. Paste that did not work, and a Shift that stayed down

Copy on the tablet, paste into Firefox on the tablet: it failed from the physical keyboard
and the on-screen one alike. Turning off the clipboard relays (see
[`docs/clipboard.md`](clipboard.md)) did not fix it, disabling pn-osk did not fix it, and a
full rollback of both extensions to 0ffc917 with a session restart did not fix it. The
description that found it came from using the thing: *a light tap of the physical Shift locks
it, the same way the on-screen Shift does.* That is not a modifier bug; it is
`org.gnome.desktop.a11y.keyboard stickykeys-enable` set to `true`, which latches every
modifier for the next key on every keyboard and survives any reload. Nothing in this
repository sets it, and nothing on the device recorded who did. It is off again, and `pn`
now warns when it is on. The extensions went back to HEAD.

The relays stay off anyway, so the tablet's own clipboard has one writer while the crashes
above are being judged.

## 4. December: the same allocation, and the bug behind the NULL

Read on 2026-12-24, after the tablet was found dead in the morning.

| Boot | Ended | What the journal shows |
|---|---|---|
| 11-25 17:39 | 12-12 11:39:25 | 11 s after a wake; the EBC driver repeating `Failed to request resume: -22` |
| 12-12 12:51 | 12-23 12:21:54 | order-10 allocation failure, `rockchip_ebc_ctx_free`, NULL dereference (1) |
| 12-23 12:22 | 12-24 05:34:23 | nothing: idle, no suspend in that boot, no kernel message, battery at 94% |

The middle one is section 1 again, this time five days after the last resume, so a wake is not
required: any modeset allocates a new context. The source of the running kernel
(`211ba27556cc`) says why it is fatal:

- `rockchip_ebc_ctx_alloc()` initialises `ctx->queue` after the buffers. If any of the seven
  fails, `rockchip_ebc_ctx_free()` walks a list head that is still all zeroes. That is the
  dereference of address 0.
- The December failure has no `GFP_DMA` in its mode, so it was `phase[1]`: a 4 MB contiguous
  block for a buffer the driver never maps for DMA.
- `rockchip_ebc_ctx_free()` frees queue entries while iterating over them, a use-after-free
  whenever the queue is not empty.

[`kernel/rockchip_ebc-survive-failures.patch`](../kernel/rockchip_ebc-survive-failures.patch) (GPL-2.0, like
the file it changes) initialises the list first, iterates safely, uses `kvmalloc` for the four
buffers only the CPU touches, and lets the three DMA buffers compact memory harder. The two
functions, extracted and run under AddressSanitizer with each of the seven allocations failing
in turn: the original crashes on all seven and the patched one returns NULL on all seven.

On the tablet, that half ran through seven completed suspends with memory filled by page cache, down to no
free 4 MB block at all, without a failed allocation. Build it against the installed headers
(`obj-m := rockchip_ebc.o`), put the module in `/lib/modules/$(uname -r)/updates/`, then run
`depmod` and `update-initramfs -u`. The packaged module stays where it is; removing the one in
`updates/` and repeating those two commands goes back to it.

The `-22` of 12-12 is a second defect in the same driver. When powering the panel fails once,
the PM core keeps the error and answers `-EINVAL` to every later request; a suspend and resume
does not clear it. The refresh thread retries without sleeping, so the picture freezes, one CPU
spins, and the journal takes on 169,000 lines in under two minutes of awake time. The first
failure is not in the journal, most likely because the flood pushed it out of the 150 MB limit.
The patch clears the stored error, waits 100 ms before trying again and rate-limits the message.
This half follows from reading the source; the failure has not been reproduced,
so its recovery path is untested. The driver with both halves has been the one in use since
2026-12-24 13:16, and two suspends on it were clean.

Neither explains 12-24. That boot left no evidence, and a panic cannot be told from a hang by
whether the tablet came back: on this board every reset powers it off. The screen can tell them
apart. The charging screen means it reset; the last picture, frozen, means it hung. On 12-24 it
was the last picture, so it hung, cause unknown. `SyncIntervalSec=15s` in
`/etc/systemd/journald.conf.d/10-sync.conf` (the default is 5 minutes) gives the next one a
better chance of leaving a trace.

## Reading it again

```sh
sudo journalctl --list-boots
sudo journalctl -b -N -o short-iso -n 40                 # how boot -N ended
sudo journalctl -k -b -N -g 'allocation failure|Unable to handle|nobody cared'
sudo journalctl -k -b -N -g IRQ_NONE | cut -c1-16 | uniq -c | sort -rn | head
```

## The baseline being watched from 2026-09-16

The state the tablet was left in to be lived with, after the session restart at 01:19 on boot
`d7abc951`. `setup/setup.sh` reproduces it on a reflash (sticky keys off in [12], the resume
unit in [14], lock in [15b]); the clipboard relays are the one thing deliberately left out.

```
typing         unit=active
idle-refresh   active
osk / panel / wave   ACTIVE (HEAD)
layout65       True
wifi-powersave off
stickykeys     off
cliprelay      inactive
clipinbox      inactive
lock           autostart=on disable-lock-screen=false idle-delay=0
autorotate     resume-unit=enabled orientation-lock=false
ime            us, mozc-on, rime
xkb-options    caps:menu, altwin:swap_lalt_lwin
```

If it dies again, the first three questions are the ones above: did it die on a wake
(`PM: suspend exit` in the last lines), is it the order-10 allocation, and did the sc7a20
flood start first. `pn` should still read like this block; anything that drifted from it is a
suspect before any code is.
