# bloodie

**A fast code editor for the Mac.** Native, drawn with Metal, written in [Blood](https://github.com/anomalyco/blood). No account and no telemetry.

![bloodie in use. While Option is held, a file of TypeScript shrinks to its signatures. A function from another file opens under the line that calls it, and a line is typed into it. While Command is held, a keyboard at the foot of the window says what each key does](preview.gif)

**There is no download yet.** The first one will be for Macs with Apple silicon and macOS 15 or newer. The code comes here with it. Watch this repository, and GitHub tells you.

## Why another editor

- **Hold Option to see the outline.** The file shrinks to its signatures. Let go, and it is as before.
- **Functions open where they are called.** Opt+F12 puts the function under your line, and you type in it. Esc closes it, and you are where you were.
- **Hold Command to see the keys.** Every key says what it does right here. There is nothing to learn first.
- **Undo outlives a restart.** What you undid, typed over or never saved is still there tomorrow, for at least 90 days. Of files that may hold secrets, loose ones in temporary folders and texts without a name, only the text you haven't saved is kept, while their tab is open.
- **Every part has a switch.** Git, the assistant, the terminal, even the colours. Cmd+K Cmd+B turns all 42 off, or back on.

![The history of a small project as a tree of branches, in red, pink and yellow, above the file one is in](screenshot.png)

*Cmd+K Cmd+Shift+G: the history, with your code still below it.*

## Compared

| | bloodie | VS Code | Zed |
|---|---|---|---|
| Open a function under the line that calls it | ✓ | ✓ | beside the text |
| Undo after a restart | ✓ 90 days or more | 50 saves | – |
| Shows which keys you can press | ✓ | a page of all keys | ✓ after one setting |
| Vim keys | ✓ | by extension | ✓ |
| Git without a terminal | ✓ | ✓ | ✓ |
| No telemetry | ✓ | opt out | opt out |
| Errors and completion without setup, in 8 common languages | ✓ all 8 | ✓ all 8 | ✓ all 8 |
| Agents that change the whole project | – | ✓ | ✓ |
| Debugger | – | ✓ | ✓ |
| Work over SSH | – | ✓ | ✓ |
| Extensions by others | – | ✓ 130,000 | ✓ 1,000 |
| Windows and Linux | – | ✓ | ✓ |

As of 28 December 2026, with VS Code 1.151.1 and Zed 1.33.0. [bloodie.dev/compare](https://bloodie.dev/compare) has more points, and where each answer comes from.

## What is in it

- **Code:** completion, renaming, fixes, formatting, several carets, snippets, Emmet and `.editorconfig`, with colours for 45 languages. TypeScript and JavaScript have types at once. C, C++ and Swift have them with Xcode's tools. For Python, Java, PHP, Rust, Go, C#, HTML, CSS and JSON bloodie fetches the server after one yes, or lets your own Go or rustup make it. HTML, CSS, JSON, ESLint and Tailwind need Node on your Mac.
- **Quick hands:** jump to any word you see: Ctrl+, and the letters on it. Record what you type and do with Ctrl+Q, and play it once, many times or to the end of the file.
- **Tests and errors:** run the test at the caret with F7 and see at its line whether it passed. For TypeScript, Python, Go, Rust, Java and Blood errors are listed for the whole project, also in files you never opened.
- **Git:** stage by line, commit, branch, rebase, push, pull and solve conflicts. In a conflict Cmd+Opt+U shows yours, theirs and the result at once, and you can type into the result. The history is a tree, and Cmd+K Cmd+Backspace undoes what git did last to your branch. Pull requests are read, reviewed and merged through your own `gh`. Open the folder above your repositories, and each file has the branch, the marks and the commit list of its own.
- **An assistant, if you want one:** Claude Code, Codex, Antigravity, Gemini, opencode, or a model on your Mac through Ollama or LM Studio. You see what it gets before it gets it, and take or refuse each change. After the first page nothing of AI is in view until you call for it, and No AI removes it altogether.
- **Lines that a model suggests:** from a small one that stays on this Mac, or from an address of yours with your own key. Nothing leaves your Mac before your yes for the folder.
- **The rest of the day:** a terminal, and previews of Markdown, pictures, SVG, PDF, tables and fonts. Markdown shows its pictures from the web after one yes.
- **Themes:** Cmd+K Cmd+T has 561, Dracula, Nord, Catppuccin and Tokyo Night among them. Each is worn while you go through them.
- **Vim's keys,** with macros, registers, `:s` and your own mappings. They are off until you want them.

Nothing of a project runs before you say yes to its folder.

## Coming from another editor

The first start is one page: where you come from, how it looks, which keys, which assistant or none, and a folder. Everything has an answer already, and Esc leaves at any moment.

After one yes it brings theme, font, settings and keys from VS Code, Cursor, Windsurf, VSCodium and Zed, and part of them from JetBrains, Sublime Text and Vim. One key puts everything back.

If you keep our keys, start with three: Cmd+P goes to a file, Cmd+Shift+P finds every command, also by the name it has in your old editor, and holding left Cmd shows the rest.

## From a terminal

```sh
bdie .                  # open this folder
bdie main.blood:12      # open a file at line 12
git diff | bdie         # open what a program prints
bdie --diff a.ts b.ts   # two files side by side
bdie --light notes.md   # a small window for one file
bdie --git              # a window with only git
bdie --install --git    # from now on git writes its messages here
```

`bdie` is short for `bloodie`, and `bdie --help` has the rest.

## How fast it is

| | bloodie | VS Code | Zed |
|---|---|---|---|
| Warm start, until the window is there | 332 ms | 687 ms | 502 ms |
| Memory with one small file | 45 MB | 607 MB | 98 MB |
| Memory with the source of VS Code open, 22,589 files | 162 MB | 735 MB | 127 MB |
| Memory with a text of 50 MB | 270 MB | 984 MB | 241 MB |
| Memory with the kernel of Linux open, 97,400 files | 294 and 295 MB | 647 and 651 MB | 162 and 165 MB |
| The source of VS Code opened for the first time, until all is calm | 2.7 s | 11.9 s | 2 s |
| The same folder opened again | 0.78 s | 11.9 s | 2.1 s |
| The kernel of Linux opened for the first time | 6.7 and 13.3 s | 7.6 and 7.7 s | 3 and 3.5 s |
| A text of 50 MB opened | 1.1 s | 7.5 s | 2.6 s |
| Size on the disk | 73.5 MB | 976 MB | 201 MB |

Measured on 29 December 2026, on an Apple M2 Ultra with macOS 27.3.1. Each is the middle of its runs, or both of them where there were only two.

Zed is ready sooner the first time in a large folder, and needs less memory for one and for a very large text. bloodie reads the whole folder at once, so that a search or a jump to a name needn't wait.

## What is missing

A debugger, work over SSH or in containers, notebooks, several projects in one window, more than two files side by side, VoiceOver, right-to-left text, suggestions that change lines you have already written, and files above 64 MB or in UTF-16. Extensions of VS Code don't run here. If you need one of these every day, keep your editor for now.

It runs on Macs only so far, not on Linux or Windows.

## Help and licence

"Report a problem" in the Help menu shows you what is sent and opens the form on GitHub filled in. You can also [open the form yourself](https://github.com/r5n-labs/bloodie/issues/new/choose), or write to [info@bloodie.dev](mailto:info@bloodie.dev).

bloodie is made by r5n-labs, under the [Apache License 2.0](LICENSE).
