# Quick switching of input method and touchpad

This is a GNOME shell extension which allows us to set up custom keyboard
shortcuts for:

- quick switching of input method (among first 10 available ones) and
- quick switching of touchpad.

This can make keyboard input experiences quick (pop-up-less), non-interfering,
stateless and deterministic while keeping the original behavior available (if
you wish).  This shortcut can automatically sets xkb to the first one before
entering ibus input method.  (This default setting fixes issues of ibus with
non-latin inputs such as xkb=ru etc. This is a configurable feature.)

I found "Disable While Typing" (in GNOME "Tweaks" -> "Keyboard & Mouse" ->
"Touchpad") is not perfect solution. Keyboard shortcuts can ensure you to avoid
touchpad interferences with minimal user efforts.

If you happen to have more than 10 input methods, they can be used through the
normal center selection panel if you don't intentionally disable pertinent
shortcuts.  If you intentionally disable such shortcuts, these convenient
keys can be used by this extension.

Due to the difference of support for `use_markup`, I make 2 packages depending
on target GNOME versions: one for GNOME 40-42, another for GNOME 43 and 44.

Due to the
[major change in GNOME 45](https://blogs.gnome.org/shell-dev/2023/09/02/extensions-in-gnome-45/),
this source code was ported to standard JavaScript modules (ESM) by Álan
Crístoffer to support GNOME 45 and after.

## Install

You can install this extension from the GNOME extension download site:

- https://extensions.gnome.org/extension/6066/shortcuts-to-activate-input-methods/

## Usage

First, you must set up all your input methods from GNOME GUI:

- `Settings` -> `Keyboard` -> `Input Sources` etc.

Then install this GNOME extensions using your browser from the GNOME extensions
site:

- https://extensions.gnome.org/extension/6066/shortcuts-to-activate-input-methods/

Afterwards, restart the GNOME shell by log-out and log-in from GUI.  You can
also use CLI `killall gnome-shell` to log out.  This is essential process to
get GNOME shell extensions to function as expected.

Then, enable this extension from GUI, e.g., `gnome-extensions-app`
(**Extensions**) in GNOME 43 or later; or from **GNOME Tweaks** menu in older
GNOME. You must set up each shortcut first to use this extension.

The pre-exiting shortcut key can't be reused.  You must disable their usage
first, elsewhere.

If you change installed input methods, you must restart this extension.

### Input Method Shortcuts (example screenshot)

![InputMethod Shortcuts](pref-im.png)

Here, I disabled `<Super>Space` and `<Super><Shift>Space` usages in "Settings"
-> "Keyboard" -> "Keyboard shortcuts" -> "Typing" before setting shortcuts
using this extension.

Please note that, if an IM (such as IBus or Fcitx) can offer its internal
shortcuts to activate input method engine (IME) and to deactivate IME by using
direct input mode just with xkb for the latin character set, switching between
IME and direct input mode within IM is quicker than using Desktop based input
method switching functionality which this extension uses.

### Touchpad Shortcuts (example screenshot)

![Touchpad Shortcuts](pref-tp.png)

Note: I now use `<Super><shift>/` instead of `<Super>.` since GNOME now use
`<Super>.` as the shortcut to activate emoji input mode.

Please note that you don't need to set all shortcut bindings.

### Operation Preference (example screenshot)

![Operation Preference](pref-op.png)

### Ideas for other shortcut keys

Here are other ideas for shortcut keys.

- `<Super>u` (**u** for US)
- `<Super>i` (**i** for International)
- `<Super>j` (**j** for Japanese)
- `<Super>k` (**k** for Korean)
- `<Super>c` (**c** for Chinese)
- `<Super>z` (**z** for Chinese=zh)

Even unusual key combos of Modifierkeys usuly not used by any OS components nor
applications can be used as shortcuts.

- `<Shift>Shift_R` -- Press `Shift_L` then press `Shift_R`
- `<Shift>Shift_L` -- Press `Shift_R` then press `Shift_L`
- `<Shift>Caps_Lock`
- `<Control>Shift_R`
- `<Control>Shift_L`
- `<Control>Caps_Lock`
- `<Alt>Shift_R`
- `<Alt>Shift_L`
- `<Alt>Caps_Lock`
- `<Super>Shift_R`
- `<Super>Shift_L`
- `<Super>Caps_Lock`
...

If some other program already binds a key combination for the shortcut, that
key combination can't be registered.  (Using `Alt_R` key as the 2nd key part
for these combos of Modifierkeys is not a good idea due to many complications.)

For example, `<Super>space` and `<Shift><Super>space` combinations are used as
the shortcut for the input method switching.  The `<Super>.` combination is
used as the shortcut to activate emoji input mode by IBus now.

This extension is written to support **key-pressed** event with multiple
Modification keys (Shift, Control, Alt, Super, ...) at the GNOME shell level.

This doesn't overcome limitation at hardware keyboard level.  Result of the
more-than-3-key-combination **key-pressed** event may dependent on the keyboard
used due to n-key [roll-over](https://en.wikipedia.org/wiki/Key_rollover)
issue. In such case, avoid using such combinations.

![InputMethod Shortcuts](pref-im-alt2.png)

Here, I use "US, intl., with AltGr dead keys" (`us+altgr-intl`) to enter
accented latin characters.  This is less stressful method than "US, intl., with
dead keys" which functions like the default Windows international environment.

### Ways to reorder input methods

If you have multiple xkb methods, you may need to reorder input methods so the
first xkb method may be set as the preferred one for IBus input methods via
quick CLI.

```sh
$ gsettings get org.gnome.desktop.input-sources sources
[('xkb', 'ru'), ('xkb', 'us'), ('ibus', 'anthy'), ('ibus', 'mozc-jp'), ('xkb', 'us+altgr-intl')]
$ gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us'), ('ibus', 'mozc-jp'), ('xkb', 'us+altgr-intl'), ('ibus', 'anthy'), ('xkb', 'ru')]"
$ gsettings get org.gnome.desktop.input-sources sources
[('xkb', 'us'), ('ibus', 'mozc-jp'), ('xkb', 'us+altgr-intl'), ('ibus', 'anthy'), ('xkb', 'ru')]
```

Since the initial login dialog starts the system using this configuration set
in the first set, the first set should be `xkb` one producing alphabet.

### Trouble shoot

If you start experienced missing key strokes after you play with this
extension, try followings to debug situation.

The keybinding of this extension can be checked quickly as follows:

```sh
 $ gsettings --schemadir ~/.local/share/gnome-shell/extensions/inputmethod-shortcuts@osamu.debian.org/schemas list-recursively org.gnome.shell.extensions.inputmethod-shortcuts
org.gnome.shell.extensions.inputmethod-shortcuts imkey-0 ['<Control>Super_L']
org.gnome.shell.extensions.inputmethod-shortcuts imkey-1 ['<Shift>Super_L']
org.gnome.shell.extensions.inputmethod-shortcuts imkey-2 ['<Super>Shift_L']
org.gnome.shell.extensions.inputmethod-shortcuts imkey-3 @as []
org.gnome.shell.extensions.inputmethod-shortcuts imkey-4 @as []
org.gnome.shell.extensions.inputmethod-shortcuts imkey-5 @as []
org.gnome.shell.extensions.inputmethod-shortcuts imkey-6 @as []
org.gnome.shell.extensions.inputmethod-shortcuts imkey-7 @as []
org.gnome.shell.extensions.inputmethod-shortcuts imkey-8 @as []
org.gnome.shell.extensions.inputmethod-shortcuts imkey-9 @as []
org.gnome.shell.extensions.inputmethod-shortcuts primary-xkb true
org.gnome.shell.extensions.inputmethod-shortcuts tpkey-0 ['<Shift><Super>question']
org.gnome.shell.extensions.inputmethod-shortcuts tpkey-1 ['<Super>slash']
org.gnome.shell.extensions.inputmethod-shortcuts tpkey-2 @as []
```

FYI: I once accidentally typed "Delete" instead of "Backspace" for the
`tpkey-2` setting it to be `['Delete']` and I lost `Delete` key.  It was not
easy to find the root cause of this error on GUI screen.

If you are concerned about collision with the GNOME's keybinding, here is a
trick to check GNOME shell's keybindings from your terminal console.

```sh
 $ gsettings list-recursively org.gnome.shell.keybindings
org.gnome.shell.keybindings focus-active-notification ['<Super>n']
org.gnome.shell.keybindings open-new-window-application-1 ['<Super><Control>1']
org.gnome.shell.keybindings open-new-window-application-2 ['<Super><Control>2']
org.gnome.shell.keybindings open-new-window-application-3 ['<Super><Control>3']
org.gnome.shell.keybindings open-new-window-application-4 ['<Super><Control>4']
org.gnome.shell.keybindings open-new-window-application-5 ['<Super><Control>5']
org.gnome.shell.keybindings open-new-window-application-6 ['<Super><Control>6']
org.gnome.shell.keybindings open-new-window-application-7 ['<Super><Control>7']
org.gnome.shell.keybindings open-new-window-application-8 ['<Super><Control>8']
org.gnome.shell.keybindings open-new-window-application-9 ['<Super><Control>9']
org.gnome.shell.keybindings screen-brightness-cycle ['XF86MonBrightnessCycle']
org.gnome.shell.keybindings screen-brightness-cycle-monitor ['<Shift>XF86MonBrightnessCycle']
org.gnome.shell.keybindings screen-brightness-down ['XF86MonBrightnessDown']
org.gnome.shell.keybindings screen-brightness-down-monitor ['<Shift>XF86MonBrightnessDown']
org.gnome.shell.keybindings screen-brightness-up ['XF86MonBrightnessUp']
org.gnome.shell.keybindings screen-brightness-up-monitor ['<Shift>XF86MonBrightnessUp']
org.gnome.shell.keybindings screenshot ['<Shift>Print']
org.gnome.shell.keybindings screenshot-window ['<Alt>Print']
org.gnome.shell.keybindings shift-overview-down ['<Super><Alt>Down']
org.gnome.shell.keybindings shift-overview-up ['<Super><Alt>Up']
org.gnome.shell.keybindings show-screen-recording-ui ['<Ctrl><Shift><Alt>R']
org.gnome.shell.keybindings show-screenshot-ui ['Print']
org.gnome.shell.keybindings switch-to-application-1 ['<Super>1']
org.gnome.shell.keybindings switch-to-application-2 ['<Super>2']
org.gnome.shell.keybindings switch-to-application-3 ['<Super>3']
org.gnome.shell.keybindings switch-to-application-4 ['<Super>4']
org.gnome.shell.keybindings switch-to-application-5 ['<Super>5']
org.gnome.shell.keybindings switch-to-application-6 ['<Super>6']
org.gnome.shell.keybindings switch-to-application-7 ['<Super>7']
org.gnome.shell.keybindings switch-to-application-8 ['<Super>8']
org.gnome.shell.keybindings switch-to-application-9 ['<Super>9']
org.gnome.shell.keybindings toggle-application-view ['<Super>a']
org.gnome.shell.keybindings toggle-message-tray ['<Super>v', '<Super>m']
org.gnome.shell.keybindings toggle-overview @as []
org.gnome.shell.keybindings toggle-quick-settings ['<Super>s']
```

Or check out put of `gsettings list-recursively` with `grep`(1) command.

## Development

### Source code

The latest development version of this source code can be available at:

- [GITHUB repository](https://github.com/osamuaoki/inputmethod-shortcuts)
  - branch `main`: support for GNOME 45 and after (version 23, 24, ...)
  - branch `backport43`: support for GNOME 43 - 44 (version 21)
  - branch `backport`: support for GNOME 40 - 42 (version 20)

### Test install of this extension

You can install this extension for testing locally by:

```sh
$ git clone https://github.com/osamuaoki/inputmethod-shortcuts
$ cd inputmethod-shortcuts
$ make install
```

This will install files into your `
~/.local/share/gnome-shell/extensions/inputmethod-shortcuts@osamu.debian.org`
directory without accessing the GNOME extension web site.

Afterwards, restart the GNOME shell by log-out and log-in from GUI.  You can
also use CLI `killall gnome-shell` to log out.  This is essential process to
get GNOME shell extension to function as expected.

### Updating this extension

See following resources:

- [GJS A Guide to JavaScript for GNOME](https://gjs.guide)
  - [Getting Started](https://gjs.guide/extensions/development/creating.html)
  - [GNOME Shell Extensions Review Guidelines](https://gjs.guide/extensions/review-guidelines/review-guidelines.html)
  - [GNOME Extension Best Practices](https://gjs.guide/extensions/review-guidelines/best-practices.html)
- [GNOME Release Calendar](https://release.gnome.org/calendar/)
- [GNOME extension upload site](https://extensions.gnome.org/upload) -- This describes how to use Shexli static analyzer, too.
- Output of `gnome-shell --verion` for the current GNOME shell version on your system.

### History of this extension

This code was started to be based on similar GNOME shell extensions and
previous method to switch input methods:

- https://github.com/matthijskooijman/gnome-shell-more-keyboard-shortcuts
- https://gitlab.com/paddatrapper/shortcuts-gnome-extension (IGNORE_AUTOREPEAT)
- https://www.mail-archive.com/gnome-shell-list@gnome.org/msg08988.html (previous method)

Resulting extension code was useful and functional for me but it had many rough
edges since this was my first javascript program without even reading its
references. Prior to getting this accepted by GNOME extension site,
**JustPerfection** guided me to fix such rough edges by making me to rewrite
practically the whole code.  Then, I rewrote whole code using ES6 style and
added touchpad controls.

For touchpad, I wanted to have 2 independent shortcuts to turn it on and off.
So I added them to this extension.  Since making toggling available was
trivial, I added it, too.  But I am not using it.

See [Keyboard shortcut customization (Input Method)](https://osamuaoki.github.io/en/2023/02/25/debian-usability-2023/#keyboard-shortcut-customization-input-method)
and [GNOME shell extension for input methods](https://osamuaoki.github.io/en/2023/06/19/gnome-im-1/)
for how I came to this extension.

As mentioned above, Álan Crístoffer updated this source for GNOME shell 45.

No more compiled GSettings uploaded in the zip file for GNOME 45+ packages (EGO-P-006)

## License

Copyright (c) 2023-2026 Osamu Aoki <osamu@debian.org>

    This program is free software; you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation; either version 2 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License along
    with this program; if not, write to the Free Software Foundation, Inc.,
    51 Franklin Street, Fifth Floor, Boston, MA 02110-1301 USA.

[GPL2+](LICENSE)
