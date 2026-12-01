# Changelog

What's new in each version of Voxi. Voxi updates itself, or [download the latest version](https://github.com/howiehill/voxi-releases/releases/latest/download/Voxi.dmg).

## 1.1.5 (1 December 2026)
- **Long dictations come out whole.** Anything over 30 seconds could lose a few words and its punctuation partway through. Now the whole dictation is written out properly, however long it is.

## 1.1.4 (1 December 2026)
- **No more stuck repeating.** Long dictations could sometimes end in a loop like "the cost of the cost of the cost…". Voxi now stops the speech engine getting stuck, and cuts any repeat that slips through down to one.

## 1.1.3 (1 December 2026)
- **Much smaller updates.** Voxi now keeps its speech engine in its own folder, so future updates are about 15 MB instead of 800 MB.

## 1.1.2 (1 December 2026)
- **Spoken punctuation.** Say "comma", "full stop", "question mark", "exclamation mark", "colon", "semicolon", "dot dot dot", "open/close bracket" or "open/close quote" to type the mark itself. "Period" works at the end of a sentence.
- **Better at hearing punctuation words.** "Dear Sir comma" no longer comes out as "Dear Sir, come on".
- **"New paragraph" works anywhere.** Saying it at the start or end of a dictation now leaves a blank line too, not just in the middle.
- **History window.** *History…* in the menu (or Settings → Dictation) opens a list of past dictations, newest first, with search, a Copy button on each one, and *Clear history…*.
- **Settings apply when you save.** Changes to the settings file apply as soon as you save it, so the *Reload settings* menu item is gone. A settings file with a mistake in it is no longer overwritten.
- **Redesigned Voxi Settings.** A proper Mac settings window with General, Shortcuts, Dictation and About tabs. Open at login, history, updates and the version number now live there.
- **Shorter menu bar menu:** quick toggles, *Voxi Settings…* (⌘,), *History…* and *Quit*. The *Press Enter after dictation* switch is gone: the send shortcut always presses Enter and the no-send shortcut never does.

## 1.1.1 (30 November 2026)
- **Record your own key bindings**, including shortcuts like ⌘\` and ⌘1, for keyboards whose fn key the Mac can't see (e.g. Logitech).
- Each mode is set as a key plus a modifier, with **None** for a key on its own. Defaults are still fn, and fn + Control.
- More reliable key handling when the microphone is slow to start.

## 1.1.0 (30 November 2026)
- First release with automatic updates.
- Custom key bindings.
- Paste without pressing Enter (hold fn + Control).
- Faster warm-up when the Mac is low on memory.
