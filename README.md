# Dictation in four steps

A recipe for a small dictation tool: press a hotkey, talk, and get text. It explains what happens behind the hotkey and how you can build a simple version of the first steps with an AI assistant.

This is not an app. There is no code in this repository. It is the idea, the logic, a list of safety rules, and a prompt you paste into your AI assistant so it helps you build your own version for your own setup.

## The problem

You would rather talk than type. Many dictation tools handle one language well and fall apart when you switch languages in the middle of a sentence.

## The four steps

1. **Hotkey, then talk.** You press a key combination, speak, and press again to stop.
2. **Cut at the pauses.** The recording is split into pieces at the natural pauses in your speech.
3. **Detect the language of each piece.** Each piece gets its own language, instead of one language forced on the whole recording. Forcing one language can turn a phrase in the other language into nonsense words.
4. **Speech model writes the text.** A speech recognition model that runs on your own computer turns each piece into text, and the text is put together and copied for you.

Then the part that makes it better over time: when you fix a wrong word, the tool remembers your fix.

The speech recognition itself runs on your computer. That is not the same as saying nothing ever leaves it: if you add extras later (for example a button that hands the text to an online translator), that part may send text elsewhere. Know what each extra does.

## Something you can do alone, today

Start with the smallest version:

1. Pick a speech recognition model that runs locally on your computer. Free ones exist; ask your AI assistant which suit your language and your machine.
2. Feed it one short recording of yourself.
3. Read the text, correct it, and write your corrections down in a word list.

That alone teaches you most of the logic. The hotkey, the pause cutting and the per-piece language come after.

## Rules it must never break

- You start and stop it. It must never record on its own.
- Show the person when it is recording. A clear sign, not a hidden state.
- Keep recordings and text on your own computer unless you chose otherwise.
- If you add a cloud extra, make it a separate, clearly labelled button.
- Make a way to delete recordings, and use it.
- Never put keys or tokens in your word list or in chats.

## What you need

- A computer with a microphone.
- A speech recognition model that runs locally.
- A way to set a global hotkey on your system and to copy text to the clipboard. Your assistant can tell you what your system offers.
- Permission settings: operating systems ask before an app may use the microphone or listen for a hotkey. Read each prompt.
- An AI assistant to help you build it.

## The prompt

Paste this into your AI assistant. It should ask you questions first. Answer honestly, including "I don't know".

````text
You are helping me build a small personal dictation tool for my own computer. I press a hotkey, talk, press it again, and the text appears and is copied. Speech recognition must run on my own computer.

Work in this order and do not skip ahead.

STEP 1 - Questions first. Ask me, a few at a time, in plain language: which operating system I use; which languages I speak and whether I mix them in one sentence; whether my computer has a good graphics chip; how comfortable I am with a terminal and code, from 1 to 5. Summarise my answers and ask me to confirm.

STEP 2 - Pick the engine. Suggest two or three speech recognition models that run locally and fit my languages and my computer. Explain the trade-off between speed and accuracy in plain words, and tell me to check each one's current licence.

STEP 3 - Plan. Propose these four steps in plain English: (1) hotkey, then record; (2) cut the recording at pauses; (3) detect the language of each piece; (4) the local speech model writes text for each piece, and the pieces are joined and copied. Ask me to approve the plan.

STEP 4 - Build in this order, one piece at a time, waiting for me between pieces: (a) transcribe one short recording from a file; (b) record from the microphone with a start and stop; (c) cut at pauses; (d) per-piece language detection; (e) the hotkey and clipboard. After each piece, show me how to test it.

Rules from the start:
- I start and stop recording. It never records on its own, and it clearly shows me when it is recording.
- Recordings stay on my computer. Offer a delete option.
- No cloud services unless I ask for one, and then as a separate labelled button.
- A corrections list: when I fix a word, save the fix and apply it next time.
- Explain every operating-system permission prompt before I click.

STEP 5 - Tests with made-up sentences that I read aloud: one language only, two languages mixed in one sentence, a long pause, a short noisy recording. Show me the results and compare "language detected per piece" with "one language forced on everything". Treat this as my own small test, not as a general claim.

Throughout: explain in plain language and do not add features I did not ask for.
````

## What a human must still check

- The text, every time. Speech recognition makes mistakes, including with names.
- That the recording indicator really shows when the microphone is on.
- Where any extra feature sends your text.
- Your own tests. A result on a few of your own sentences says little about other voices, languages or rooms.

## Limits and honesty

- Free local speech recognition exists, but it may not be tuned for mixed languages. Your own test will tell you.
- Operating systems change their microphone and hotkey permissions. Check the current steps for yours.
- I am not affiliated with any speech model or operating system. You are responsible for what you record.

## Questions

DM @tyrvo.tools on Instagram.

Licence: CC BY 4.0 (see LICENSE).
