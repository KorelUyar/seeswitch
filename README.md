# SeeSwitch

**See your windows before you switch.**

Hold ⌘ and press Tab. Instead of only icons you see your windows, also the ones on other desktops. Let go, and
you are there. SeeSwitch is a free app for the Mac, in English and German.

This repository holds the downloads. The page with pictures: [seeswitch.uyarid.com](https://seeswitch.uyarid.com)

## What it does

- **Three previews:** icons only, the windows of the chosen app as pictures, or the chosen window at full size where it stands.
- **Grouped by desktop,** with one dot per window. Full screen and minimised windows are there too.
- **Type to search** while you hold ⌘.
- **More than switching:** ⌥W closes a window, ⌥M minimises it, ⌥Q quits the app, ⌥H hides it. A letter without ⌥ only ever searches.
- **⌘ and the key below Esc,** or the one beside the left ⇧, goes through the windows of the app in front.

## Private

No account, no tracking. Pictures of your windows stay in memory: they are never saved and never sent. SeeSwitch goes
online only to ask this repository once a day whether there is a newer version, and you can switch that off. Password
managers never show a picture or a title, and you can add other apps to that list.

With both permissions SeeSwitch sees your windows with their titles, and the keys you press. It reacts only while you hold ⌘.
None of it is saved, and none of it leaves your Mac. The source code isn't public.

## Install

Needs macOS 14 or later. Tested so far on macOS 27 with Apple silicon.

1. Download `SeeSwitch.dmg` from the [latest release](https://github.com/KorelUyar/seeswitch/releases/latest), open it and
   drag SeeSwitch onto Applications.
2. Open it. macOS says it can't check the app: SeeSwitch is signed, but not notarised by Apple. Click Done.
3. In System Settings → Privacy & Security, scroll to Security and choose **Open Anyway**.
4. The first start explains the two permissions. **Accessibility** lets ⌘Tab reach SeeSwitch, and that one is enough for the
   icons. **Screen Recording** is for the pictures. macOS may ask for it again from time to time.

## Good to know

- **If SeeSwitch quits or crashes,** Apple's own ⌘Tab is back at once. SeeSwitch changes no setting of macOS.
- **Before an exam with Safe Exam Browser, quit SeeSwitch.** If you forget, it stands aside by itself while the exam runs.
- **How it gives a window the keyboard:** macOS often brings a window to the front but leaves the keyboard elsewhere. So
  SeeSwitch sends the chosen app a small signal. By its form it is a mouse click, far outside every window, and it presses
  nothing. Password fields and macOS' login and permission windows never
  get it, and nobody gets it while Safe Exam Browser runs. A program that listens to mouse
  events, such as a click counter, may notice it.
- **To remove it,** quit SeeSwitch and drag it to the Trash. You can take away the two permissions in System Settings →
  Privacy & Security.

## Something wrong?

[Open an issue](https://github.com/KorelUyar/seeswitch/issues) and say which macOS you have and what you did. Please leave
out pictures of windows with private things in them.

SeeSwitch is free to use, at work too: see [LICENSE.txt](LICENSE.txt). It is made by [KorelUyar](https://uyarid.com), next to [Rewarp](https://rewarp.uyarid.com). Mac, macOS and Safari
belong to Apple.
