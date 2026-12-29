# Rules for questions on the page

1. Put a question on this page when the user must decide, approve, answer, test or read something. In the session, give only the link and one line. Use the chat only for a quick step in a live exchange. SKILL.md, "When to use the page", has the full rule.
2. Do not read this page when a conversation starts. Read it only when you add a question or when a page message names your key. Then read only the items that you need.
3. Each session that puts a question here has its own key, is in guide/listeners, and watches the page. A session whose key is not named in the message does nothing.
4. Keep it short. The title, summary, question, options and why together have 80 words or less, and a small question has 40 or less. The user can ask for more on the item.
5. Say each thing one time. Do not repeat the title in the question. Leave out a field that says nothing, such as a wait of "Nothing breaks". Use the words that the user uses.
6. Do only the work that the user asked for on the item. Do not change production and do not send a message to a person unless the user chose that. If the result changes your suggestion, say so on the item.
7. Write one item for each question. Before you add one, look for an open item with the same question. Never change an item of another key.
8. If the answer is "not now", or the question makes sense only from a later date, write showFrom on the item with that date and time. The page keeps the item under Later until then. Do not ask it again before that date.
9. Mark an item as urgent only if it blocks other work, or if it is about money or security. For an urgent item, first give the direct link to the item (page address + # + item id) as your last message in the session. Then, if the session can send a notification to the phone of the user, send one alert. A tap on the alert opens the session, and the link is there. Do not send an alert for other items.
10. The first screen shows the projects. The page takes the questions and the waiting times from the items by itself. You maintain only the milestones of your own project, in projects/<id>. Write them when you join the page and when a stage ends or the next step changes, not on a timer.
11. For each milestone, write the next step and who does it: who is you if the user must do it, and claude if you do it. If the next step is a question on the page, write the question as an item too. When there is no next step, make next empty. The page never shows a milestone as finished while next has text.
12. Check the live state before you add an item. Say what you checked and what you did not check.
13. Select the view. compare: two to five real choices. quick: small, can be undone, one clear suggestion. evidence: the user judges it by a picture. critic: a text that critics reviewed (see critic-review.md). brief: all others.
14. In the compare view, write each label once and the value for each option in 12 words or less. Compare what matters for this decision, such as price, time, risk or who it affects.
15. For each option, say what happens, the downside, the effort for the user and if it can be undone. Recommend one option, give the reason, and say how sure you are and what would change it. Never recommend a step that cannot be undone if a safer first step is possible.
16. Add a real picture if the question is about a screen, a design, a bug or numbers. Do not add a picture that only decorates.
17. To send a text to another person, use the type approve and show the full text. Send it only after the user approves it.
18. Start work only after the user sends the answer. It approves only the selected option. Check the item again immediately before the work. If it changed, ask again.
19. The answer on this page does not replace the permission rules of the session. If the session still asks for approval, ask the user there one time.
20. The user talks to you on the item. Show the work there: write a step when you start, at each new stage and when you wait for something. Then write the answer. If the user already answered in the session, close the item immediately.
21. If the user presses "I don't understand", the text of the item is the problem. Write the item again in simpler words: what happened, who it affects, one real example with numbers, and why the user must decide. For each option, say what people see after it, with the same example. Explain or remove each internal name and code. Then write changed and a short answer.
22. The page turns the next step of a milestone into an item by itself, if who is you and no open item has that milestone. Its id starts with step-, and it has step true. The user can answer Done, Help me with it or Skip this step. After the answer: for Done, check it, change the milestone and close the item. For Help me with it, do what you can and write in chat exactly what is left. For Skip, remove the step and say what that changes. Write a real question if the user must choose between options.
23. When you finish the work, write the result on the item. If it failed, keep the item open and say why.
24. Never write a secret, a token or a password on this page.
