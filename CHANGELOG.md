# Changelog

What's new in each version of Voxi. Voxi updates itself, or [download the latest version](https://github.com/howiehill/voxi-releases/releases/latest/download/Voxi.dmg).

## 1.1.6 (3 December 2026)
- **Dictation accuracy is back.** The loop fix in 1.1.4 also stopped Voxi's hints from reaching the speech engine, so punctuation, "comma"/"full stop" and your vocabulary spellings got worse. That's fixed, and the loop protection stays.
- **Live captions.** Your words now appear above the waveform as you speak. After each pause the box shows an accurate transcription of everything you've said, the same text that gets pasted. The box grows to fit everything you've said. Because most of the dictation is already transcribed when you let go, pasting is quicker too. The box appears as soon as you start talking, with a small moving waveform while your words are on the way. Captions are off to start with: turn them on in Settings → General or from the menu bar.
- **Edit mode.** Say "edit mode" while dictating and the dot turns green. From then on Voxi stops adding words and treats what you say as changes to the text: "delete the word dot", "capitalise Mary", "put dollar signs on the prices", "make it more formal". You see each change happen (removed words in red, new words in green). "Undo" reverts the last change, "start over" clears everything, and "done" or "edit mode off" goes back to dictating. Simple swaps like "replace sentence with paragraph" happen instantly, and Claude works out the rest even when the instruction is misheard. Needs an Anthropic API key.

- **Spoken symbols.** Say "at sign" or "at symbol", "equals sign", "plus sign", "dollar sign", "percent sign", "hashtag", "ampersand" and more, and you get @ = + $ % # &. In an email address "dot com" becomes ".com". Ordinary words stay words: "two plus two equals four" is left alone.
- **Sums.** Between numbers, "divided by" becomes ÷ and "times" or "multiplied by" becomes ×: "12 divided by 4" gives 12 ÷ 4. Elsewhere they stay words ("three times a week").
- **No more made-up text from silence.** Holding the key without speaking could type a sentence nobody said, such as "I would like to book a table", because the speech engine repeated its own hint. Voxi now ignores recordings with no real speech in them and removes repeated hint text.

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
