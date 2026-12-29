# Data format of the page

The page has a database. Each heading below is one part of it.

## A question

items/<id>: key (your key), owner {key, project, thread (name of the session), url (its claude.ai address, if it has one, also the Remote Control address of a session on a computer)}, project, order, state open|done, type decide|approve|answer|check|info (default decide), layout compare|quick|evidence|brief|critic, kind (2 or 3 words), urgent true, askedAt (time from the clock, never change it), asOf (date of the check, for example 26 Dec), sure high|medium|low, sureWhy, title, summary, wait, question, options [{id, label, what, downside, effort, undo, image}], rec (option id), why, multi, showFrom (ISO date and time: the page keeps the item under Later until then), proof (https link to the result: a finished item shows it as See the result).

## Optional fields of a question

compare [{label, values {optionId: text}, best: optionId}], image (address of an uploaded asset), imageAlt, imageCaption, checked [], unchecked [], facts [{label, value}], background, next, links [{label, url}]. approve: draft {to, subject, text}. check: steps [].

## A question with critic issues

Only for a text that critics reviewed. Set layout critic and type approve. The first option approves. critic {goal (one line), text (the current text, plain), issues [{id, title, why, new (exact text of the fix), old (exact text in critic.text that new replaces) or after (exact line in critic.text; new goes below it), fix (only if the suggestion must read differently from new)}], fixed [small points that you already corrected]}. Five issues or fewer, the most important first. The answer is in decisions/<id>.issues {issueId: {choice accept|change|skip, text, why}}.

## What to read

After a message: read only the named items, with decisions/<id>, or the chat documents where itemId is the id.

## An answer from the user

Write taken {at, by} on the item first. If taken is newer than the message, stop: another session has it. Do the work. Write state done and result. If the answer is "Already handled", do no work. An answer can also be only a note, with no option selected. The user can delete a question on the page. If the item does not exist, do no work and do not add it again.

## The conversation on a question

A line "ASK <id>" is a question or work on an item. Write each message as a new document chat/<id>-<time in ms>: {itemId, key, from: "claude", kind: "step" or "answer", text, at}. Always take at from the clock, never a rounded time. A step is one short sentence. An answer has text (one to three sentences) and can have facts [{value, label}], points [], links [{label, url}], image and imageAlt. The answer ends the work. If the item changed, update it and write changed (one sentence).

## Listeners

guide/listeners has one entry for each session: the key as the field name, with {key, project, thread, at, door, doorAt}. door is the address of the Send button of this session, and doorAt is the time when the session started to watch it. The page shows the button only if doorAt is there and more than one session listens. guide/home {key, project, thread, space, url (the address of this page)} is the session that looks after the page itself: it gets the comments from Improve this page (feedback) and the page errors (errors).

## Versions

guide/version {page (version of the live page), sha256 (hash of the page.html that you published), at, checkedAt (last time that a session looked for a newer plugin)}. guide/update {version, note, at, askedAt} makes the page show the button "Update now". The page writes askedAt when the user presses it. See "Keep Deciderly up to date" in SKILL.md.

## Last visit

guide/visit and guide/checks belong to the page: what was there at the last visit of the user, and when the user asked for a check of the milestones. The page shows from them what is new. Do not write them.

## Settings of the user

guide/prefs {hideProjects [], hideTypes [] (types that the user wants only in the chat), cards (false = small questions only in the chat), rule (own rule of the user), order, start, update (empty = the page updates by itself, ask = ask first), by, at} has the settings of the user. Only the user changes them, on the page. Write a question for a hidden project as usual: the user can show it again.

## Projects and milestones

projects/<id>: name (the same text as project on your items, because the page joins them by name), order, at (the last time that you checked the milestones, from the clock, also if nothing changed), url (its claude.ai address, if it has one), milestones [{id, name, next (one short sentence), who you|claude (who does the next step), since (ISO time when it started to wait for the user), done, total, unit (for example steps finished), proof (link to the result)}]. done, total and unit make the progress bar. Leave them out if you do not count. An item can have milestone (the id), and the page then shows the question under that milestone. Seven milestones or fewer. Read the document again before you change it, and never change the project of another session.

## Sessions and updates

Optional. threads/<key>: one document for a session that works on a milestone: {project (id), milestone (id), title, url, state ok|you|bad|done, lastAt, since, outcome (one sentence), needs (what the user must do in the session, not a question that is on the page)}. bad means that a problem stopped it. meta/status {at, ok, error, refresh} is only for a scheduled update: refresh is daily, and the page warns when the update did not run or when ok is false.

## Links

Page address + # + your key opens your items. # + item id opens one item. No # opens the first screen: the projects, or all questions if the user chose that in Settings.
