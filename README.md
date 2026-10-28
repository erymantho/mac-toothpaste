# Toothpaste

A macOS menu-bar clipboard history manager that pastes by **simulating keystrokes**
instead of ⌘V, so it works where the normal paste path is blocked: RDP sessions,
VM consoles, browser-based terminals, and password fields.

Inspired by [0xpaste](https://github.com/mypetcheetah/0xpaste) (Windows, Electron).
Native Swift, no third-party dependencies, ~2.7 MB.

<img src="docs/panel.png" width="360" alt="The Toothpaste panel: a pinned entry with an accent stripe, a password from a manager shown as dots, and recent clipboard entries.">

## Install

Two steps. The whole thing takes a few minutes, most of it waiting for the toolchain.

**1. The Swift toolchain**, if you don't have it yet:

```sh
xcode-select --install
```

This returns at once and opens an installer window, which can appear *behind* Terminal.
Click **Install** there and wait until it says the software was installed. Anything run
before that only asks for the tools again: on a new Mac even `git` is part of them.
`git --version` printing a version number means you are ready.

**2. Clone, sign, build:**

```sh
git clone https://github.com/erymantho/mac-toothpaste.git && cd mac-toothpaste
make cert
make install
```

`make cert` creates a local signing certificate, once per Mac. `make install` builds the
app, puts it in `~/Applications` and starts it.

Then grant **Accessibility** when the app asks. It explains why and links straight to
the right settings pane.

The blocks carry no comments on purpose: zsh, the default shell, does not treat `#` as a
comment when you type or paste a command, so it would hand the rest of the line to the
command as arguments.

### Why the certificate step

macOS ties the Accessibility permission to the app's code signature. Without a stable
certificate, every rebuild produces a different signature and macOS revokes the
permission, so you would re-approve it after every single build. `make cert` creates a
self-signed certificate that lives only in your login keychain.

It will report `CSSMERR_TP_NOT_TRUSTED`. That is expected for a self-signed root and
does not stop anything. Note that `security find-identity -v` **hides** such
certificates, so use it without `-v` when looking for it.

Create it **once**. Two certificates with the same name make the build pick
whichever the keychain happens to list first, and that order is not stable, which
makes the permission reset at random. `make cert` refuses to create a second one.

### Why build rather than download

An app you download is quarantined, and Gatekeeper rejects anything that is not
notarised by Apple, which needs a paid developer account. An app you build locally is
not quarantined and simply runs. Building also means the signing certificate is
*yours*, so your permission does not depend on anyone else's certificate not expiring.

## Using it

Press **⌃⌥V**, or click 📝 in the menu bar. ⌃⌥V is the default; Settings → General
records another shortcut.

1. **Pick an item.** The panel stays open and the item is *armed*.
2. **Click the field you want it in.** Any window will do, including one inside a
   remote session. That click is what chooses the destination.
3. It types, and the row fills in your accent colour as it goes. **Esc cancels**
   mid-stream, wherever focus is.

<img src="docs/armed.png" width="360" alt="An armed entry: the panel stays open with a banner reading 'now click the field you want this typed into', and the chosen row is outlined.">

Picking an item does not send it. The panel stays open and waits, so the click that
follows is what decides where the text lands. That is the whole reason it works inside
a remote session, where the caret sits wherever you last clicked on the far side.

Start typing to search; Esc clears it. ↑/↓ move the selection, ⏎ arms it. Pin an item
to keep it. Drag the panel by its header; it reopens where you left it.

Or drag an entry straight to the field: let go over it and Toothpaste clicks there and
types. Letting go back over the panel cancels. This one clicks for you, so it is worth
aiming — let go over a button and that button is what gets clicked. Switch it off in
Settings → General and dragging an entry does nothing.

Right-click 📝 for the menu, or the gear in the panel for settings. *Appearance* there sets
every window light or dark regardless of the system, if you would rather not follow it.

## History is a session thing

**Nothing unpinned is written to disk.** Restart the app and the history is empty
except for what you pinned. Pinning is how you say "this one should stick around", and
what you pin is saved as **plain text**: readable JSON in
`~/Library/Application Support/com.michaelsmith.toothpaste/history.json`, not encrypted.

Items a password manager marks as secret show as dots and are never written to disk,
pinned or not. Verified against 1Password and Bitwarden. A pinned secret's pin is grey,
because it lasts only until Toothpaste quits. How much counts as secret is the password
manager's choice, not Toothpaste's: Bitwarden's app, for one, marks everything it copies,
usernames included.

The dots hide text on screen and nothing more; they are not encryption. *Show secrets from
password managers as dots*, in Settings → General, switches them off, and secrets still
stay off the disk.

Browsers give their extensions no way to mark a copy, so a password copied from a password
manager's *browser extension* is recognised by where it came from instead — for more than
forty password managers, and for copies made in the extension's toolbar popup. That was
measured with Bitwarden's extension in Brave. The rest follows from Chromium's source, so
it should work the same for the other password managers, and in Chrome and other Chromium
browsers such as Edge, Arc and Vivaldi. It does not cover a copy made from a password
manager's menu inside a web page, which the browser credits to that web page, nor Safari
or Firefox, which do not say which extension a copy came from. Those show as ordinary
text.

To see what an app puts on the clipboard when it copies, run
`swift scripts/inspect-pasteboard.swift` in your checkout and copy something within 90
seconds. It never prints what you copied.

The `clear` button confirms itself: click once, it becomes *sure?*, click again. It
leaves pinned entries alone.

## Typing profiles

Local Mac apps and remote sessions need opposite settings, so the destination app
decides which profile applies. Two ship by default:

- **Mac apps**: the Mac's own layout, Option combinations allowed
- **Windows via RDP**: the US layout, no Option, no Unicode fallback, slower pacing.
  Claims Windows App, Devolutions RDM, Omnissa Horizon and VMware Fusion.

The panel header shows which profile is in force; the menu beside it overrides the
automatic choice.

In Windows App, leave *Keyboard Mode* on **Scancode**, its default. That is the mode that
reads key codes, which is what Toothpaste types. Its Unicode mode typed nothing at all in
testing on 11.4.1, not even from the Mac's own keyboard.

**Layout check** in Settings is the one worth knowing about: pick a profile, paste any
text, and see exactly which characters that layout cannot produce, *before* typing a
password into a remote machine.

<img src="docs/layout-check.png" width="620" alt="Layout check: with the Windows via RDP profile selected, 113 characters are reachable and three of them (e-acute, u-umlaut and the euro sign) are reported as impossible to type.">

Over RDP an unproducible character is skipped and reported rather than guessed. Guessing
would type the letter `a`, because the Unicode fallback pairs its payload with virtual
key 0, which *is* the A key, and RDP clients read the key code rather than the
payload.

## Updating

Toothpaste checks for a new version at launch and every six hours while it runs; when
there is one, the menu bar icon gains an arrow and Settings → Updates offers to install
it. Pressing the button quits Toothpaste, pulls and rebuilds from the checkout you
installed from, and starts the new version — about a minute, no terminal. It shows the
release notes first, for every version since yours and split into what is new and what
was fixed, so you see what you are getting before you take it. When it worked, the arrow
on the menu bar icon is gone and Settings → Updates shows what is new since your old
version. When it did not, the old version comes back and a window says why, with the
build log a click away.

(A copy on 1.2.x shows only the newest version's notes, as plain text — the update that
takes it past 1.2 is still run by its own older updater.)

Two things it says in the confirmation, and they are both true: unpinned history is never
written to disk, so it is gone after the restart, and the button **builds and runs
whatever is in the repository**. That is already what `git pull && make install` does —
the button just removes the terminal from in front of it. If you would rather keep that
step, switch off *Check for updates* and do it by hand:

```sh
git pull
make install
```

Your certificate does not change, so the Accessibility permission survives either way.

A clone from before 2026-09-15 sits on a history that was rewritten once that day.
Depending on your git settings, `git pull` stops at *divergent branches*, *not possible to
fast-forward* or *unrelated histories*; with `pull.rebase` set it goes through, skipping
the old copies of the same commits. If it stops, clone again and `make install` from
there; your certificate carries over, and so does the permission.

Checking for updates is the only thing Toothpaste does over the network. It asks your own
clone's remote for its version tags; nothing about you or your clipboard is sent.

[CHANGELOG.md](CHANGELOG.md) says what each version changed. Settings → Updates shows
which one you are running, and the commit it was built from.

## Commands

```sh
make cert              # one-time: create the signing certificate
make install           # build, install to ~/Applications, run from there
make run               # alias for install
make verify            # the three checks below, then capture and persistence on the copy
                       # in ~/Applications (make install first to check a change). It
                       # quits and reopens the app, so unpinned history is lost, and
                       # uses your real clipboard; its text and history.json are put back
make verify-watcher    # the capture and secret rules, on a private pasteboard;
                       # touches nothing of yours, safe to run any time
make verify-layout     # the character → keystroke map, for eight layouts
make verify-typing     # the keys and flags the engine would post; posts none
make appearances       # render every window in light and dark, to dist/appearances
make reset-permission  # clear a stuck Accessibility grant for this bundle id
make clean             # remove .build/ and dist/
```

Run the installed copy rather than `dist/Toothpaste.app`. The Accessibility grant
follows the code signature and applies to either, but launch-at-login registers a path
that `make app` deletes, and two registered copies show up twice in Launchpad.

If the app insists the permission is missing while System Settings shows it enabled,
the entry is stale: `make reset-permission`, then `make install` and grant once.

## How it was built

Written collaboratively with [Claude Code](https://claude.com/claude-code), by someone
who had not written Swift before: the first working version in two days, and everything
since in daily use. That is worth stating plainly rather than leaving you to guess from
the commit history.

It also explains [`PLAN.md`](PLAN.md), which is unusually detailed for a project this
size: a development log of what was decided and why, including the approaches that were
tried and failed. If you fork this and touch the typing engine, read section 3 first.
It will save you the day it cost here.

Most of it was measured against real RDP sessions, real password managers and real
hardware, and where a conclusion comes from reading source instead, the log says so.
Where a conclusion turned out to be wrong, the correction is in the log next to the
original reasoning.

## Licence

[MIT](LICENSE). 0xpaste is MIT too. No code was taken from it, since this is a
from-scratch Swift implementation, but the licence choice follows it deliberately.

## What this is, plainly

It types your clipboard contents as synthetic keystrokes, and that works in password
fields too, because Secure Input Mode does not block it. That is the point of the tool,
and it also means it is functionally an autotyper. If you are putting it on a managed or
shared machine, that is worth raising with whoever looks after it.

It also clicks, out of the box. *Drag an entry to a field to click and type there* is on
by default, and dropping an entry makes Toothpaste post a mouse click of its own at the
point you release, before it types — so it is an autoclicker as well. Switch it off in
Settings → General and it only ever posts keystrokes.

It can also update itself, which means it can fetch code and run it. That is inherent to
installing by building from source — you already trust the repository — but a button that
does it without a terminal is worth knowing about for the same conversation.
