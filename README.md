# Deciderly

One page for every question Claude has for you.

When Claude works on more than one project, its questions get lost in long chats. Deciderly puts them on one private page. You see one question at a time, with the options side by side, what Claude suggests and how sure it is.

![The first screen of Deciderly with three example projects and their milestones](docs/home.png)

![A project with its milestones and questions](docs/project.png)

## What you can do

- **See all projects first.** The first screen has one line for each project: how far it is, what waits for you and for how long. Open a project to see its milestones and questions, and press Start to answer them one by one. The numbers on top count all projects: what needs you, what is urgent, what waits for 3 days or more, what is in progress. Press a number to see only that.
- **See what is new.** The page remembers your last visit and lists the new questions, answers, milestones and finished work since then. You can also see everything that happened in the last 24 hours or 7 days.
- **See since when.** Each question shows how long it waits and the exact time.
- **Trust the milestones.** Each answer also asks Claude to check the milestones of that project. If they can be old, the page says so, and one button asks Claude to check.
- **Know who is next.** Each milestone says if the next step is yours or Claude's. A step that only you can do opens as a question, and you answer it on the page.
- **Decide fast.** Compare the options in a table, or accept the suggestion with one key.
- **Say "I don't understand".** One button, and Claude writes the question again in simpler words, with an example.
- **Read what happened before.** Each question has a short background and the real words from the conversation, so you can decide without looking for the chat.
- **Find what got lost.** Press Deep search. Claude looks in the conversations it can read for open questions and promises, and brings each one as a full decision. A report shows each search and what it left out, and a settled point does not come back.
- **See what to improve.** The project check lists things such as questions that are too old, old pull requests or rules that say the same thing. Choose the points, and Claude does them. It asks you before it deletes, merges or sends something.
- **Use it on the phone.** The first screen is a short list, and the header takes you from project to project.
- **Speak instead of type.** Text fields have a microphone button in Chrome and in the desktop app. It uses the dictation of Claude.
- **Ask back.** Ask "why not the second option?" or "make another design" on the question. You see each step and the answer there.
- **Get a second opinion on a ticket.** Critics check the text. You accept, change or skip each suggested fix, and the text updates at once.
- **Answer any type of question.** Decisions, texts to approve, open questions, tests and reports.
- **Leave it for later.** Choose this evening, tomorrow, Sunday, or any date and time in a calendar. The question comes back by itself. Claude can also set a date for a question that is not for now.
- **Keep work and personal apart.** Use one page for everything, or a separate page for each space.
- **Ask for something yourself.** Press New request. Ask Claude to prepare a decision, with the options and a suggestion, or give Claude a task. Claude asks you first before it sends, deletes, buys or publishes something. In a session, write `Put this on Deciderly`.
- **Choose what comes here.** In Settings, choose which types of question Claude puts on the page and which stay in the chat. Add your own rule, for example "Always ask me here about money". You can also hide a project.
- **Delete old questions.** One question, or all open questions of a session.
- **Send once.** A choice is saved at once, and you can undo it. Your answers go to the Claude session that asked only when you press Send. Press Send now to send one answer at once.

## Install

You need a paid Claude plan with artifacts.

In Claude Code:

```
claude plugin marketplace add shayafek/deciderly
claude plugin install deciderly@deciderly
```

Then start a session and write:

> Set up Deciderly

Claude asks if you want one page or separate pages, for example Work and Personal. Then it makes your own private copy and gives you the link.

## Get new versions

Turn this on one time, and new versions come by themselves:

1. In Claude Code, write `/plugin`, open **Marketplaces**, select `deciderly` and turn on auto-update.
2. Your page follows by itself: when Claude uses the new plugin, it updates the page and tells you what is new. If you prefer a question first, select **Ask me first** in Settings on the page.

Your link, questions and answers stay the same. If you changed the page yourself, Claude always asks first.

To update one time by hand: `claude plugin update deciderly@deciderly`. Then write `Update my Deciderly page`. Do this one time if your page is older than 1.5.0.

## Optional: reminders (beta)

Deciderly itself runs no code on your computer. If Claude still asks decisions only in the chat, add the small second plugin, only in the projects where you want it:

```
claude plugin install deciderly-hooks@deciderly --scope project
```

It has two hooks, and this is all that they do:

| When | What runs | What it does |
|---|---|---|
| After Claude compacts a long conversation | One `echo` command with a fixed text | Reminds Claude of the page and its open questions |
| When Claude ends a turn | One question to a small Claude model | Reads Claude's last message. If a real decision is only in the chat, Claude puts it on the page. Quick questions stay in the chat |

- **Cost:** the second hook uses a little of your Claude usage at the end of each turn.
- **Privacy:** Claude's last message goes to Claude with your own account. Nothing goes to another place.
- **If a hook fails**, Claude Code shows a notice and goes on.
- **Tested so far:** the reminder command prints its text on Windows and Linux. A real compaction and the check at the end of a turn are not tested in a real session yet. Tell us what you see in [#8](https://github.com/shayafek/deciderly/issues/8) and [#9](https://github.com/shayafek/deciderly/issues/9).
- **Windows without Git Bash:** Claude Code runs the reminder in PowerShell and can show a warning about that. The reminder still works.
- **To remove it:** `claude plugin uninstall deciderly-hooks@deciderly --scope project`.

## Examples

Write these in a Claude session:

1. `Set up Deciderly` makes your page, one time.
2. `Compare three ways to add sign-in to this app and put the decision on Deciderly` gives you a question with the options side by side.
3. `Write a ticket for the export button, do a critic review and put it on Deciderly` gives you the ticket with suggested fixes to accept, change or skip.
4. `Put this on Deciderly` makes a decision from what you just discussed.
5. `Put every open question from this session on Deciderly` moves all open questions to the page.
6. `Ask me this on Deciderly next Monday` keeps the question under Later until that day.

## Your data

- The page is an artifact in your own Claude account. It is private until you share it. Do not share your own page publicly. Share this repository or the demo.
- Your questions, answers and messages are in the database of your artifact.
- This project has no server, and the author gets no data.
- Quick answers on the page go to Claude with your own account and usage. A deep search and a project check use your Claude plan too.
- The page loads two fonts from Google Fonts. It connects to nothing else outside Claude.

More in [PRIVACY.md](PRIVACY.md).

## Limits

- Claude updates the milestones, at the end of a stage and after your answers. If work goes on in a session that writes nothing to the page, the page cannot see it. The questions and the waiting times are always current.
- A deep search reads only what your Claude session can read. In some apps that is only the conversation where it runs.
- An answer reaches Claude only while a session listens to the page. If none listens, the page tells you and keeps your answer.
- Tested in Claude Code. Other Claude apps can differ.

## If something does not work

| Problem | What to do |
|---|---|
| "Claude cannot receive answers now" | Open the Claude session that asked and write `Read my answers on Deciderly`. The page kept them |
| "Not picked up" on an answer | The session is closed or busy. Do the same as above |
| Claude does not find the page | Write `Set up Deciderly` again. Claude looks for your page before it makes a new one |
| Claude cannot publish the page file | Write `Copy the Deciderly page to the working folder and publish the copy`. Some apps do not let Claude publish from the plugin folder |
| Work and personal questions are mixed | Write `Make a separate Deciderly page for this project` |
| You updated the plugin and the page looks the same | Write `Update my Deciderly page to the new version`. Your questions stay |
| The page shows an error | It is in the database of the page. Write `Check the errors on Deciderly` |

## Demo

[Try the demo](https://claude.ai/artifact/WKYyXQojhe3KfgvGRHK8sa), or open `demo/index.html` in a browser. It has example questions and a pretend Claude. It saves and sends nothing.

## Work on it with us

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you start, so that nobody does the same task twice.

## Help and feedback

Open an [issue](https://github.com/shayafek/deciderly/issues). Do not put private data in it.

## Not affiliated

Deciderly is a community project. It is not made or endorsed by Anthropic.

## License

MIT
