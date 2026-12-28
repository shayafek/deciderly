# Data format of the page

The page has a database. Each heading below is one part of it.

## A question

items/<id>: key (your key), owner {key, project, thread (name of the session), url (its claude.ai address, if it has one)}, project, order, state open|done, type decide|approve|answer|check|info (default decide), layout compare|quick|evidence|brief|critic, kind (2 or 3 words), urgent true, askedAt (time from the clock, never change it), asOf (date of the check, for example 26 Dec), sure high|medium|low, sureWhy, title, summary, wait, question, options [{id, label, what, downside, effort, undo, image}], rec (option id), why, multi, showFrom (ISO date and time: the page keeps the item under Later until then).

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

guide/listeners has one entry for each session: the key as the field name, with {key, project, thread, at}. guide/home {key, project, thread, space} is the session that looks after the page itself: it gets the comments from Improve this page (feedback) and the page errors (errors).

## Settings of the user

guide/prefs {hideProjects [], hideTypes [], order, by, at} has the settings of the user. Only the user changes them, on the page. Write a question for a hidden project or type as usual: the user can show it again.

## Links

Page address + # + your key opens your items. # + item id opens one item. No # opens the full list.
