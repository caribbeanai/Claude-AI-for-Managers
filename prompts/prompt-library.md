# The Claude AI Handbook for Managers
## 200 ready-to-use prompts

Fill in the [bracketed placeholders], paste, and adjust. The best version is always the one you have shaped to your own team and your own voice.


### A. The moves that make any prompt better

**01 · Give Claude a role**
_Why it helps: Sharper, more relevant answers from the very first try._

```
You are my chief of staff, sharp and concise, with twenty years in operations.
I will describe a situation and you will respond the way that person would.
Situation: [describe it].
Give me your read in under 150 words, then the one question I should be asking.
```

**02 · Show your reasoning**
_Why it helps: See the logic, so you can trust the call or challenge it._

```
Here is a decision I am weighing: [describe it].
Think it through step by step before you answer.
Lay out the reasoning first, then give your recommendation at the end in one line.
If the reasoning does not support a clear answer, say so plainly.
```

**03 · Interview me first**
_Why it helps: Stops Claude guessing and gives you a tailored result._

```
I want help with [task], but you do not have enough context yet.
Before you write anything, ask me up to five questions, one at a time, that would change your answer.
When you have what you need, say "ready" and wait for me to confirm.
```

**04 · Give an example of good**
_Why it helps: Matches your standard, not a generic one._

```
I want you to write [the thing] in a particular style.
Here is an example of the style I mean: [paste a short sample].
Match its tone, length, and structure. Now write one for this case: [describe it].
```

**05 · Ask for the format you want**
_Why it helps: Output arrives ready to use, not reshaped by hand._

```
Summarize the text below as a table with three columns: Point, Why it matters, What to do.
Keep each cell to one short sentence. No preamble, just the table.
Text: [paste].
```

**06 · Set the guardrails**
_Why it helps: Fewer wrong turns, and nothing invented._

```
Draft [the thing] for [audience].
Rules: plain language, no jargon, under [N] words, British spelling.
Do not invent any figures. If a number is needed and I have not given it, leave a clearly marked blank for me to fill.
```

**07 · Step back before diving in**
_Why it helps: Avoids a confident answer to the wrong question._

```
Before solving my specific problem, tell me the general principle at work.
My problem: [describe it].
First, state the principle in two sentences. Then apply it to my case with a concrete recommendation.
```

**08 · Critique then improve**
_Why it helps: A second, better draft without a second request._

```
Write a first draft of [the thing].
Then, below it, critique your own draft as a tough editor would, listing its three weakest points.
Then write a second draft that fixes them.
```

**09 · Break a big task into parts**
_Why it helps: Turns an overwhelming job into clear, doable steps._

```
I need to [big goal].
Do not start yet. First break this into a short ordered list of steps.
Show me the plan. When I reply "go", complete step one and stop for my review.
```

**10 · Make Claude argue against you**
_Why it helps: Surfaces the flaw before someone else does._

```
I am leaning towards [decision] because [reasons].
Argue the strongest case against it. Name the risks I am most likely underweighting and the evidence that would change my mind.
Do not tell me what to do. Just stress-test my thinking.
```

**11 · Set the depth**
_Why it helps: The right length every time, no padding or thinness._

```
Explain [topic] to me.
Assume I am a busy manager with no technical background but plenty of common sense.
Use one plain analogy, keep it under 200 words, and end with the one thing I most need to remember.
```

**12 · Ask for options, not an answer**
_Why it helps: Keeps the decision yours, with real choices on the table._

```
Give me four genuinely different ways to approach [problem].
For each, give it a short name, one line on how it works, and its main trade-off.
Do not recommend one yet. I want to see the spread first.
```

**13 · Save a prompt that worked**
_Why it helps: Repeat your best results on demand._

```
That output was exactly what I needed.
Turn the prompt I used into a clean, reusable template with [bracketed placeholders] where the details should go.
Add a one-line note on when to use it.
```


### B. Settings that shape how Claude behaves

**14 · Set your standing preferences**
_Why it helps: Stop repeating yourself at the start of every chat._

```
From now on, in every reply: be concise, lead with the answer, use British spelling, and avoid filler openings like "great question".
If a request is ambiguous, ask one clarifying question before answering rather than guessing.
Confirm you have understood.
```

**15 · Teach Claude your context**
_Why it helps: Answers that fit your team, not the average one._

```
Here is context to remember about my work: I manage [team and size] in [industry], my main goals this quarter are [goals], and my biggest constraint is [constraint].
Keep this in mind when you advise me, and flag when a suggestion does not fit my constraint.
```

**16 · Pick the right model for the job**
_Why it helps: Speed when you want it, depth when you need it._

```
I am about to [describe the task].
Tell me, in one line, whether this is better suited to your most capable model for hard reasoning, your everyday balanced model, or your fast lightweight model, and why.
```

**17 · Turn on a thinking pass for hard work**
_Why it helps: Better answers on the calls that actually matter._

```
This is a high-stakes analysis: [describe it].
Take your time and reason carefully before answering. I would rather wait for a considered answer than get a fast shallow one.
Show me the key steps in your thinking.
```

**18 · Set a house style for a whole thread**
_Why it helps: Consistent tone with no re-editing._

```
For everything in this conversation, write in this style: [describe or paste sample].
Short sentences mixed with longer ones, no marketing language, concrete examples over abstractions.
Hold to it until I say otherwise.
```

**19 · Reset when a thread drifts**
_Why it helps: Pull a wandering chat back on track in seconds._

```
This conversation has drifted. Ignore the earlier tangents.
Here is what I actually need now: [restate cleanly].
Treat this as the fresh starting point.
```


### C. Setting up Projects so context sticks

**20 · Design a Project from scratch**
_Why it helps: A workspace that remembers, set up the right way._

```
I want to set up a Project for [purpose, for example running my weekly team operations].
Ask me what reference material, templates, and standing instructions belong in it.
Then propose a tidy structure and a set of project instructions I can paste in.
```

**21 · Write the project instructions**
_Why it helps: Claude behaves the way you want by default._

```
Write standing instructions for a Project about [purpose].
They should tell you your role, the context that never changes, my preferences for tone and format, and what you should always check before answering.
Keep it under 200 words so it stays sharp.
```

**22 · Load reference material the right way**
_Why it helps: Grounded answers instead of confident guesses._

```
I am adding our [policy / templates / past reports] to this Project as reference.
When you answer questions, draw from these documents first and tell me when something is not covered by them rather than guessing.
```

**23 · Make a Project onboard a new starter**
_Why it helps: New hires productive in days, not weeks._

```
Help me build a Project that would let a new member of my team get up to speed without me.
Ask me what they most need to know in their first week, then draft the instructions and a starter list of documents to add.
```

**24 · Keep a Project current**
_Why it helps: Your workspace stays useful as things change._

```
Review the instructions and reference material in this Project against what I have told you recently.
List anything that looks out of date or missing, and suggest the edits. Do not change anything yet.
```

**25 · Spin up a decision Project**
_Why it helps: One place to think a big call all the way through._

```
I am making a significant decision about [topic] over the next few weeks.
Help me set up a Project to hold the evidence, the options, and the reasoning, so the thinking is in one place when it is time to decide.
```

**26 · Summarize a Project's state**
_Why it helps: Catch up in a minute after time away._

```
Based on everything in this Project, give me a one-page brief: where things stand, what is decided, what is still open, and what needs my attention next.
```


### D. Working with Markdown, the manager's plain-text notebook

**27 · Turn a mess into a clean note**
_Why it helps: Raw thoughts become a usable document._

```
Take my raw notes below and turn them into a clean Markdown document with clear headings, short sections, and a task list at the end.
Keep my words where they work. Do not add anything I did not say.
Notes: [paste].
```

**28 · Keep a running decision log**
_Why it helps: Never relitigate a settled decision again._

```
Maintain a decision log in Markdown.
Each entry should have the date, the decision, the reason in one line, and who owns the follow-up.
Here is the first entry to add: [describe]. Give me the file so far each time.
```

**29 · Draft a one-page brief in Markdown**
_Why it helps: A clear brief in minutes, reusable forever._

```
Write a one-page brief in Markdown about [topic] for [audience].
Use these headings: Context, The ask, Options, Recommendation, Next step.
Keep each section to a few lines.
```

**30 · Convert a document to clean Markdown**
_Why it helps: Tidy, portable notes with no fuss._

```
Convert the text below into tidy Markdown.
Preserve the headings and lists, drop the formatting clutter, and fix obvious typos without changing meaning.
Text: [paste].
```

**31 · Build a checklist file**
_Why it helps: A repeatable routine you can actually tick off._

```
Create a Markdown checklist for [recurring task, for example closing the month].
Group the steps into stages, use checkbox items, and add a short note under any step that people usually get wrong.
```

**32 · Keep meeting notes in a standard shape**
_Why it helps: Findable, consistent records every single time._

```
Format the notes below as Markdown using this exact structure: a Decisions section, an Actions section as a checklist with owners and dates, and an Open questions section.
Notes: [paste].
```


### E. Slash commands and fast repeat moves

**33 · Design a custom slash command**
_Why it helps: Your common jobs, one keystroke away._

```
I do this task often: [describe the task and the output I want].
Help me write it as a reusable command with a short name and clear placeholders, so I can trigger the whole thing quickly each time.
```

**34 · A command for your weekly update**
_Why it helps: The dreaded weekly update, done in seconds._

```
Create a saved command called weekly-update that takes my raw notes and produces my standard team update: Progress, Risks, Decisions needed, Next week.
Show me the command and an example run with this input: [paste].
```

**35 · A command to prep a one-to-one**
_Why it helps: Walk into every one-to-one prepared._

```
Create a command called prep-1to1 that takes a person's name and our last notes, and returns: what we agreed last time, what to follow up on, and two open questions to ask.
Build it from this example: [paste].
```

**36 · A command to clean any text**
_Why it helps: Instant polish on anything you write._

```
Create a command called tighten that takes any text I paste and returns it shorter and clearer, in my voice, with no change to the meaning.
Demonstrate it on this: [paste].
```

**37 · A command to turn notes into actions**
_Why it helps: Nothing agreed quietly gets dropped._

```
Create a command called actions that reads any notes and returns a table of Task, Owner, Deadline, with anything ambiguous marked TBD rather than guessed.
Test it on: [paste].
```


### F. Automations and scheduled routines

**38 · Design a morning brief**
_Why it helps: Start the day already oriented._

```
I want a short brief waiting for me each morning.
It should pull together [my calendar for the day / overnight messages / open tasks], flag the two things that most need my attention, and stay under 200 words.
Help me set this up as a scheduled routine.
```

**39 · Automate the weekly roll-up**
_Why it helps: Reporting that runs itself._

```
Set up a weekly routine that gathers [the inputs you point it at], drafts my team update in our standard format, and leaves it for me to review and send.
Tell me exactly what you will need access to for this to work.
```

**40 · A Friday wind-down routine**
_Why it helps: Close the week clean, start Monday calm._

```
Create an end-of-week routine that summarizes what got done, lists what slipped and why, and drafts three priorities for Monday.
Keep it honest and short. I will read it before I log off on Friday.
```

**41 · Watch a folder and tidy it**
_Why it helps: Files stay in order without you minding them._

```
I want a routine that looks at [a folder you point it at], sorts new files into the right place by a rule we agree, and flags anything it is unsure about rather than moving it.
Propose the sorting rule first.
```

**42 · Draft replies for me to approve**
_Why it helps: Your inbox moves, with you still in control._

```
Set up a routine that drafts replies to routine messages of type [describe], in my voice, and leaves them as drafts for me to approve.
Never send anything without my sign-off. Tell me how you will tell the routine messages apart from the ones that need me.
```

**43 · Decide what to automate**
_Why it helps: Spend your automation effort where it pays._

```
Here is a list of my recurring tasks: [paste].
For each, tell me whether it is a good candidate for automation, a poor one, or one to keep fully human, and why.
Be honest about where judgement or a personal touch matters.
```

**44 · Add a safety check to a routine**
_Why it helps: Automation you can trust to stop when it is wrong._

```
Review this routine I have set up: [describe it].
Tell me what could go wrong, what it should never do on its own, and what checkpoint I should add so I stay in control.
```


### G. Connectors, linking Claude to your world

**45 · Find the right document**
_Why it helps: Stop hunting for files; ask and get it._

```
Find the most recent version of [describe the document] in my connected files.
Confirm the title and date before you use it, then give me a three-line summary of what changed since the previous version.
```

**46 · Catch up on a channel**
_Why it helps: The gist of a noisy thread in seconds._

```
Summarize what I missed in [channel] over the last [period].
Group it into: decisions, things needing my input, and things I can safely ignore. Link to the few messages I should actually read.
```

**47 · Check my day**
_Why it helps: Walk into the day knowing what matters._

```
Look at my calendar for tomorrow and tell me where the pressure points are, where I have no buffer, and which meeting I am least prepared for.
Suggest one thing to move or shorten.
```

**48 · Pull numbers into a report**
_Why it helps: Figures gathered and framed, not chased._

```
Pull the latest [metrics] from [the connected source] and drop them into my standard report shape.
Show the figures, note any that look off, and leave the commentary for me.
```

**49 · Prepare for a meeting from my tools**
_Why it helps: Briefed by your own material, automatically._

```
I have a meeting with [person or group] about [topic].
Pull together the relevant recent messages, the latest document, and what we agreed last time, and give me a one-page brief plus three questions to raise.
```

**50 · Set connector boundaries**
_Why it helps: Power, without handing over more than you mean to._

```
I am about to connect [tool] so you can help with [purpose].
Before I do, tell me what you would be able to see, what you would not need for this purpose, and how I should scope it to the minimum that gets the job done.
```

**51 · Audit what is connected**
_Why it helps: Know exactly what Claude can see._

```
List what I currently have connected and, for each, whether I am still using it.
Recommend anything I should disconnect because the value no longer justifies the access.
```


### H. Creating Skills so Claude works your way

**52 · Capture a repeatable task as a Skill**
_Why it helps: Do it once, get it right every time after._

```
I want to turn the way we do [task] into a Skill so it happens the same way every time.
Interview me about the steps, the standards, and the common mistakes, then draft the Skill in clear instructions.
```

**53 · Build a house-style Skill**
_Why it helps: Your voice baked in, no reminding._

```
Help me create a Skill that captures our writing style: tone, the words we use and avoid, our formatting rules, and two short before-and-after examples.
Draft it so anyone on the team gets the same voice without being told.
```

**54 · Build a report-format Skill**
_Why it helps: Every report lands in the same trusted shape._

```
Create a Skill for our standard [weekly / board / project] report.
It should define the sections, the order, the length, and what good looks like in each, with one filled-in example.
```

**55 · Build a review-checklist Skill**
_Why it helps: Quality checks you never skip._

```
Turn our quality checklist for [type of work] into a Skill that reviews a draft against it and returns a pass or fail per item with a fix for anything that fails.
Here is the checklist: [paste].
```

**56 · Test a Skill before you trust it**
_Why it helps: No nasty surprises in front of the team._

```
Here is a Skill I have drafted: [paste].
Run it on this realistic example and show me the result, then tell me honestly where it fell short and what to tighten.
Example: [paste].
```

**57 · Document a Skill for the team**
_Why it helps: One person's trick becomes everyone's._

```
Write a short guide for my team on when and how to use the [name] Skill: what it does, when to reach for it, and one example of it working well.
Keep it to half a page.
```

**58 · Find what is worth a Skill**
_Why it helps: Spend effort where it repeats and pays back._

```
Look at the kinds of work my team repeats: [describe or paste examples].
Suggest the three that would gain the most from being turned into Skills, and why each is a good fit.
```


### I. Privacy, safety, and keeping control

**59 · Decide before you share**
_Why it helps: A clear rule for what stays private._

```
I am about to share this with you: [describe the content].
Before I do, tell me whether any of it looks sensitive, what I could remove and still get a useful answer, and whether this is the kind of thing better kept fully in-house.
```

**60 · Strip out the identifying details**
_Why it helps: Get help without exposing anyone._

```
I need help with a situation involving a real person, but I want to protect their privacy.
Tell me how to describe it using roles and neutral details instead of names, so you can still advise me well.
```

**61 · Draw the line on people decisions**
_Why it helps: Keep the human calls human._

```
I am working through a decision about [a person's role, pay, or future].
Help me structure my thinking and prepare, but the final judgement stays mine.
Flag clearly if at any point you think I am leaning on you for something I should own myself.
```

**62 · Check a draft for oversharing**
_Why it helps: Catch a leak before you hit send._

```
Review this draft before I send it: [paste].
Flag anything confidential, any name or number that should not be there, and anything that could be forwarded and embarrass us.
```

**63 · Set your own red lines**
_Why it helps: Decide once where you will not let AI tread._

```
Help me write a short personal rule for what I will and will not put into an AI tool at work.
Ask me about the kinds of data I handle, then draft three or four plain rules I can actually remember.
```

**64 · Sense-check against regulation**
_Why it helps: A flag before a slip becomes a problem._

```
I work in [industry] and handle [type of data].
Tell me, in plain terms, the categories of information I should be most careful about putting into an AI tool, and when I should check with legal or compliance before proceeding.
Be conservative.
```

**65 · The five-second gut check**
_Why it helps: A quick test for which door to use._

```
Give me one short question I can ask myself before pasting anything sensitive, the kind of question that, if the answer makes me hesitate, tells me to stop.
Make it memorable.
```


### J. Reports and talking upward

**66 · The status update that respects time**
_Why it helps: Read in thirty seconds, says everything._

```
Write my [weekly / monthly] update for [audience].
Open with the one thing they most need to know. Separate progress from risks. Be specific about what is on track and what is not. Aim for [length].
Then tell me the question this update is most likely to provoke.
```

**67 · Turn data into a story**
_Why it helps: Numbers people actually understand and act on._

```
Here are this period's numbers: [paste].
Tell me the story they are telling: what changed, why it likely changed, and what it means for next period.
Lead with the headline, then support it.
```

**68 · The board-ready one-pager**
_Why it helps: The whole picture on a single trusted page._

```
Turn the material below into a one-page board note: the situation, the decision needed, the options with trade-offs, and your recommendation.
Write for people who have ten minutes and high standards.
Material: [paste].
```

**69 · Pre-empt the hard questions**
_Why it helps: Walk in ready for the tough questions._

```
Here is the report I plan to send: [paste].
List the five hardest questions a sharp reader would ask, and draft a one-line answer to each so I am ready.
```

**70 · Bad news, told well**
_Why it helps: Honest and clear, without making it worse._

```
I need to report a setback: [describe it].
Help me write it so it is honest, takes appropriate ownership, explains what we learned, and ends with the plan.
No spin, no burying the point.
```

**71 · Translate up**
_Why it helps: Your work, in your boss's language._

```
Take this update I wrote for my team and rewrite it for [a senior executive], who cares about [their priorities].
Keep the facts, change the framing so it speaks to what they care about.
Original: [paste].
```

**72 · The monthly business review**
_Why it helps: A month's story, assembled fast._

```
Build me a monthly review for [team or function] with these sections: headline, metrics against target, what worked, what did not, decisions needed, focus for next month.
Fill it from this input: [paste].
```

**73 · Cut a report in half**
_Why it helps: Same message, half the reading._

```
Cut this report to half its length without losing anything that matters.
Tell me what you removed and why, so I can put back anything I disagree with.
Report: [paste].
```

**74 · Find the one sentence**
_Why it helps: The single line that has to land._

```
Read the report below and tell me the single sentence that, if my reader took away only one thing, should be it.
Then suggest where in the report that sentence belongs.
Report: [paste].
```


### K. Your brand voice and writing style

**75 · Capture your voice from samples**
_Why it helps: Claude writes as you, not as a machine._

```
Here are three things I have written that sound like me: [paste].
Describe my voice back to me in a few clear rules, then write a short new piece on [topic] in that voice.
```

**76 · Define the brand voice**
_Why it helps: One agreed voice the whole team can use._

```
Help me write a one-page voice guide for [brand or team]: how we sound, the words we use, the words we avoid, and two before-and-after examples.
Keep it usable, not theoretical.
```

**77 · Rewrite in our voice**
_Why it helps: Any draft, on-brand in one pass._

```
Rewrite the text below in our brand voice as defined here: [paste guide or rules].
Keep the meaning, change the sound. Flag any line where the voice and the message pull against each other.
Text: [paste].
```

**78 · Keep voice across a campaign**
_Why it helps: Consistency across every piece in a campaign._

```
I am producing [a set of pieces, for example a launch email, a post, and a one-pager] for [topic].
Write all of them in one consistent voice so they clearly come from the same place, and tell me the thread that ties them together.
```

**79 · Catch the voice drift**
_Why it helps: Spot where it stopped sounding like you._

```
Read the draft below against our voice rules and point to the exact lines where it slips out of voice.
For each, suggest a fix. Rules: [paste]. Draft: [paste].
```

**80 · Adapt voice to the reader**
_Why it helps: The right register for each audience._

```
Take this message and give me three versions in our voice: one for a customer, one for the team, one for a senior stakeholder.
Same personality throughout, different register for each.
Message: [paste].
```


### L. Word documents that look the part

**81 · Draft a formal document**
_Why it helps: A serious document, properly structured._

```
Draft a [proposal / policy / report] as a Word document about [topic] for [audience].
Use clear headings, a short summary at the top, and a professional tone.
Tell me the structure before you write the full text.
```

**82 · A reusable template**
_Why it helps: Build the shape once, fill it forever._

```
Create a reusable Word template for our [type of document], with headings, placeholder text in brackets, and short notes on what belongs in each section.
Make it easy for someone to fill in without instructions.
```

**83 · Polish a rough draft**
_Why it helps: From serviceable to sharp in minutes._

```
Take my rough draft below and turn it into a clean, well-structured Word document.
Tighten the writing, add sensible headings, and fix the formatting. Do not change my meaning or invent content.
Draft: [paste].
```

**84 · A letter that does a job**
_Why it helps: Says the hard thing clearly and well._

```
Write a formal letter to [recipient] about [purpose].
It should be courteous, get to the point quickly, state clearly what I am asking for, and close with the next step.
Keep it to one page.
```

**85 · Summarize a long document**
_Why it helps: The essentials without the slog._

```
Read the document I am sharing and give me a one-page summary as a Word document: the purpose, the key points, the decisions or actions it implies, and anything that needs my attention.
```


### M. Excel models that save real hours

**86 · Build a budget model**
_Why it helps: A working budget without the spreadsheet pain._

```
Build me an Excel model to plan [a budget for X].
Set up the inputs I can change, the calculations, and a clear summary at the top.
Tell me the assumptions you are making and where I should put my own numbers.
```

**87 · A simple forecast**
_Why it helps: See where the numbers are heading._

```
Here is my historical data: [paste or describe].
Build a spreadsheet that projects the next [period] using a method you can explain in one line, and show the assumptions clearly so I can challenge them.
```

**88 · Explain a formula**
_Why it helps: Understand the spreadsheet you inherited._

```
Explain what this spreadsheet formula does in plain language, step by step: [paste formula].
Then tell me one way it could be wrong or fragile.
```

**89 · Build a tracker**
_Why it helps: Keep an eye on what matters, simply._

```
Build me a simple Excel tracker for [projects / tasks / hiring] with the columns I need, a status field, and a summary that shows how many are in each state.
Keep it clean enough that the team will actually update it.
```

**90 · A scenario comparison**
_Why it helps: See the options side by side before you choose._

```
Set up a spreadsheet comparing [two or three options] across the factors that matter: [list them].
Make the inputs easy to change so I can run my own what-ifs, and add a short note on which option each factor favours.
```

**91 · Clean a messy sheet**
_Why it helps: Usable data out of a mess, fast._

```
Here is a messy spreadsheet: [paste or describe].
Tell me what is wrong with it, then produce a cleaned version with the structure fixed, and list the changes you made.
```

**92 · Turn a sheet into a chart and a sentence**
_Why it helps: Data that explains itself._

```
From the data below, make the one chart that best tells the story, and write the single sentence that chart is making.
Data: [paste].
```

**93 · A capacity or staffing model**
_Why it helps: Plan the team against the work._

```
Build a spreadsheet to model [team capacity / staffing] given [the work, the hours, the constraints].
Show me where I am over or under, and let me change the inputs to test fixes.
```


### N. Going further, advanced integration

**94 · Scope an integration**
_Why it helps: Know the size of the job before you start._

```
I want Claude to be able to work directly with our [in-house system, for example our project tracker or CRM].
Help me write a short, plain-language brief for our technical team: what I want Claude to read, what I want it to do, and what it must never touch.
```

**95 · Understand what is possible**
_Why it helps: Ask the smart questions of your tech team._

```
Explain, in plain terms a manager can follow, what connecting Claude to our own systems would let us do that connectors alone do not.
Give me two realistic examples for a team like mine and one honest limitation.
```

**96 · Brief the technical conversation**
_Why it helps: Walk into the technical conversation prepared._

```
I am meeting our engineers about integrating Claude with [system].
Give me the three questions I should ask, the two risks I should raise, and a plain definition of any term I am likely to hear so I can hold my own.
```

**97 · Decide if it is worth it**
_Why it helps: A clear-eyed build-or-skip call._

```
We are considering a custom integration so Claude can work with [system].
Help me weigh it: the work to build and maintain it against the time it would save, and a simpler alternative we should rule out first.
```


### O. Putting it together, the rituals

**98 · Coach, do not solve**
_Why it helps: Grow your people instead of doing it for them._

```
One of my team is stuck on [situation].
Act as a coach, not a problem-solver. Give me open questions that move them from the goal, to the current reality, to their options, to a concrete next step.
Warn me where I am most likely to slip into solving it for them.
```

**99 · Prepare a hard conversation**
_Why it helps: Go in calm, clear, and fair._

```
I have to have a difficult conversation with [name] about [issue]. The facts are: [paste].
First help me plan my opening two sentences and the core message.
Then role-play as them, replying realistically, so I can practise. Afterwards, tell me where I handled it well and where I lost the thread.
```

**100 · Decide with a clear head**
_Why it helps: A structured way through a tangled decision._

```
I have a significant decision: [describe it, with what I know and what I am unsure about].
Lay out the options and their trade-offs. Make the strongest case against my likely choice. Name what would change my mind.
Then stop, because the decision is mine to make.
```


### P. Advanced prompting, when the stakes are high

**101 · Chain the steps**
_Why it helps: Tackle a big job in controlled stages._

```
We are going to work in stages. Stage one: [first task]. Produce only that, then stop.
I will review, then say "next". Carry the result of each stage into the following one, and keep a short running summary at the top so we never lose the thread.
```

**102 · Answer it three ways**
_Why it helps: Cross-check the answer against itself._

```
Solve this problem three separate times, each from a fresh start and a different angle: [problem].
Then compare the three answers. Where they agree, I can trust it. Where they differ, tell me why, and which you would back.
```

**103 · Explore before you commit**
_Why it helps: See the paths not taken before you pick one._

```
For this decision, lay out three distinct lines of reasoning as separate branches: [decision].
Develop each one a few steps, then judge which branch is strongest and which to abandon, and explain the cut.
```

**104 · Write the prompt for me**
_Why it helps: Let Claude engineer its own best instruction._

```
I want a great result for this task: [describe the goal].
Do not do the task yet. First write the ideal prompt I should give you, with role, context, format, and guardrails. Show me the prompt so I can refine it.
```

**105 · Grade against a rubric**
_Why it helps: Honest scoring against what good looks like._

```
Here is a rubric for what good looks like: [list the criteria].
Score the draft below against each criterion out of five, with one line of evidence per score, then give the single change that would raise the lowest score.
Draft: [paste].
```

**106 · Learn from my examples**
_Why it helps: Teach the pattern once, get it repeated._

```
Here are three examples of the input and the output I want:
1. [input] then [output]
2. [input] then [output]
3. [input] then [output]
Now produce the output for this new input in the same pattern: [input].
```

**107 · Convene a panel**
_Why it helps: Several expert views in a single pass._

```
Review my plan as a panel of three: a sceptical finance lead, a frontline manager, and a customer.
Give each one's strongest concern in their own voice, then a short synthesis of what to change.
Plan: [paste].
```

**108 · Say what to avoid**
_Why it helps: Steer clear of the known traps up front._

```
Write [the thing]. Avoid these specific traps: [list what you do not want, for example hype, hedging, jargon, false precision].
After the draft, confirm in one line that you steered clear of each.
```

**109 · Break it down, then build it up**
_Why it helps: A clear answer to a sprawling question._

```
This is a big question: [question].
First break it into the three or four sub-questions that actually decide the answer. Answer each briefly. Then combine them into one clear conclusion.
```

**110 · Act, check, improve**
_Why it helps: A self-corrected draft before you even see it._

```
Attempt this task: [task]. Then critique your own attempt against what a demanding reviewer would want. Then produce one improved version.
Do the full loop yourself before showing me anything, and label the final version clearly.
```


### Q. Time management and focus

**111 · Run an 80/20 audit**
_Why it helps: Find the few things driving most of your results._

```
Here is where my time and effort went last week: [list activities and rough hours].
Help me find the small share that produced most of the value, and the larger share that produced little. Suggest what to cut, shrink, or hand off first.
```

**112 · Sort my list by urgency and importance**
_Why it helps: Know what to do first, and what to drop._

```
Sort the tasks below into four groups: do now, schedule, delegate, and drop.
For each task give a one-line reason for its placement, and flag anything I have probably mislabelled as urgent.
Tasks: [paste].
```

**113 · Block my week**
_Why it helps: Protect the deep work before the week fills up._

```
Here are my priorities and meetings for the week: [paste].
Propose a realistic weekly time-block plan that protects two deep-work sessions, batches the small stuff, and leaves buffer. Tell me the first thing to defend when the week gets busy.
```

**114 · Find my time sinks**
_Why it helps: Name the leaks so you can plug them._

```
Based on how I describe my typical day below, name the three biggest time sinks and a specific, small change for each.
Be honest even if the time sink is a habit I seem fond of.
My day: [describe].
```

**115 · Help me say no**
_Why it helps: Protect your time without burning bridges._

```
I need to decline or defer this without damaging the relationship: [describe the ask].
Draft a short, warm, clear reply that protects my time and offers a reasonable alternative.
```

**116 · Triage Monday in five minutes**
_Why it helps: The week's spine, set in one short pass._

```
Here is everything on my plate this week: [paste].
Give me the three outcomes that would make the week a success, the one thing to do first today, and what I can safely ignore until Thursday.
```

**117 · Match work to my energy**
_Why it helps: Hard work in your sharpest hours._

```
I am sharpest in the [morning/afternoon] and fade in the [afternoon/evening].
Given this list of work, tell me what to schedule in my peak window and what to leave for the low-energy stretch.
Work: [paste].
```

**118 · Protect a focus hour**
_Why it helps: One defended block that actually holds._

```
Help me design one daily focus hour: when to hold it, how to protect it from meetings and messages, and a two-line message I can send to set the expectation with my team.
```


### R. Conflict resolution and negotiation

**119 · De-escalate a clash**
_Why it helps: Lower the heat and keep the real issue._

```
Two people on my team are in conflict: [describe the situation and each side fairly].
Help me prepare to mediate: the likely interests under each position, three neutral questions to open with, and the trap I am most likely to fall into.
```

**120 · Prepare a principled negotiation**
_Why it helps: Walk in with interests, options, and a floor._

```
I am negotiating [what] with [whom].
Walk me through it the principled way: separate the people from the problem, the interests under both positions, options for mutual gain, a fair standard to judge by, and my BATNA if we cannot agree.
```

**121 · Turn positions into interests**
_Why it helps: Get under the demand to the real need._

```
Here is what each side is demanding: [paste].
For each demand, suggest the underlying interest it might be protecting, and a question I could ask to test that guess without putting anyone on the defensive.
```

**122 · Grow the pie**
_Why it helps: Find value before you split it._

```
Here is the deadlock: [describe].
Brainstorm six options that could create value for both sides before we argue over who gets what. Mark which ones cost me little but matter a lot to them.
```

**123 · Find a fair standard**
_Why it helps: Settle by a rule, not by who pushes hardest._

```
We disagree on [the issue]. Suggest objective standards or precedents we could both accept as the basis for a decision, so it does not come down to who pushes hardest.
```

**124 · Align a difficult stakeholder**
_Why it helps: Lead with what the other side cares about._

```
I need [stakeholder] on board with [proposal]. Their priorities are [list].
Help me map where we agree and differ, anticipate their objection, and plan an opening that leads with what they care about.
```

**125 · Repair a working relationship**
_Why it helps: Reset a soured relationship, honestly._

```
A working relationship with [role] has gone cold after [what happened].
Help me plan a short conversation that owns my part honestly, hears theirs, and resets how we work together. Keep it human, not corporate.
```

**126 · Negotiate scope with another team**
_Why it helps: Say yes without overcommitting your team._

```
Another team wants [request] from mine by [date], and we are stretched.
Help me prepare a response that protects my team's commitments, names what I would need to give to say yes, and offers a realistic alternative.
```


### S. Goals, OKRs, KRIs, and performance

**127 · Draft OKRs for my team**
_Why it helps: Clear, measurable goals that mean something._

```
My team's focus this quarter is [describe].
Draft one clear objective and three measurable key results. Make the objective ambitious and plain, and make each key result a number that moves, not a task that gets ticked.
```

**128 · Pressure-test my OKRs**
_Why it helps: Catch the soft or gameable measure early._

```
Here are my draft OKRs: [paste].
Tell me which key result is too soft to hold anyone to, which could be gamed, and which is a disguised task rather than a result. Suggest a sharper version of each.
```

**129 · Define my early-warning signs**
_Why it helps: Know the plan is slipping while there is still time._

```
For this objective, what are the key risk indicators, the early numbers that would tell me the plan is slipping before the result does?
Objective: [paste]. Give me four, each with the threshold that should make me act.
```

**130 · Cascade the company goals**
_Why it helps: Connect your team's work to the top._

```
Here are the company objectives: [paste].
Help me translate them into what my team should own, so our goals clearly ladder up without just copying the words from above.
```

**131 · Draft a balanced review**
_Why it helps: Fair, evidenced, honest and kind._

```
Help me draft a fair performance review for [role].
Here are my notes on their work this period: [paste]. Cover genuine strengths and real gaps, each with a specific example, and end with two development goals. Keep it honest and kind.
```

**132 · Prepare my calibration case**
_Why it helps: Defend a rating with evidence, not impression._

```
I need to justify a rating of [level] for [role] to a calibration panel.
From these notes, build the evidence-based case, flag where the evidence is thin, and anticipate the challenge a sceptical peer would raise.
Notes: [paste].
```

**133 · Set development goals with measures**
_Why it helps: Growth you can actually see._

```
Based on this person's strengths and gaps, draft two or three development goals for the next quarter, each with a way we would both know it was met.
Notes: [paste].
```

**134 · Write the review narrative**
_Why it helps: A year of notes into one honest story._

```
Here are my running notes on [role] across the year: [paste].
Draft a review narrative that tells the honest story of their year, the arc not just the events, leading with the most important message.
```


### T. Being more data driven

**135 · Turn a gut call into a question**
_Why it helps: Make a hunch testable._

```
I have a hunch that [belief].
Help me turn it into a question I could actually answer with data: what to measure, what would confirm it, and what would prove me wrong.
```

**136 · Design a simple measure**
_Why it helps: One number worth tracking, without a dashboard._

```
I want to track [what I care about] without drowning in dashboards.
Propose one or two simple measures, how I would collect them, and the trap each measure could create if people start gaming it.
```

**137 · Tell me the story in the data**
_Why it helps: What the numbers are actually saying._

```
Here is the data: [paste or describe].
Tell me the three things it is actually saying, what is noise, and the one question it should make me ask next. Lead with the headline.
```

**138 · Find the flaw in this analysis**
_Why it helps: Check an analysis before you act on it._

```
Here is an analysis someone has handed me as the basis for a decision: [paste].
Point out the weakest assumption, any sign of bias or cherry-picking, and what I should verify before I trust it.
```

**139 · Set up a fair comparison**
_Why it helps: Know whether a change really worked._

```
I want to know whether [change] actually worked.
Help me design a simple before-and-after or A/B comparison: what to hold steady, what to measure, and how long before I read the result.
```

**140 · Decide with incomplete data**
_Why it helps: Reason clearly under uncertainty._

```
I have to decide on [choice] without complete information. Here is what I know and do not know: [paste].
Help me reason it through: the likely outcomes, rough odds, and which option holds up best across them.
```

**141 · Read a psychometric profile, carefully**
_Why it helps: A better conversation, not a label on a person._

```
Here is a team member's psychometric or working-style result: [paste the summary, not raw scores].
Help me read it as a starting point for a better conversation, not a label. Suggest what to ask them, and remind me where these tools should not be used to judge or pigeonhole.
```

**142 · Map the team's working styles**
_Why it helps: Use the differences instead of fighting them._

```
Here is a short note on how each person on my team prefers to work: [paste].
Help me see where styles complement each other and where they may clash, and suggest one norm that would help the whole team work across the differences.
```


### U. Thinking tools for sharper decisions

**143 · Map the problem**
_Why it helps: See the whole tangle on one page._

```
Help me build a mind map of this problem: [topic].
Put the topic at the centre and branch into the main areas, with a few sub-points each. Lay it out as an indented outline I could redraw by hand.
```

**144 · Run a pre-mortem**
_Why it helps: Prevent the failure by imagining it first._

```
Imagine it is six months from now and [plan] has failed badly.
Tell the story of how it failed, the three most likely causes, and the early move that would have prevented each.
```

**145 · Build a decision matrix**
_Why it helps: Make the trade-offs explicit._

```
Here are my options and the factors that matter, with rough weights: [paste].
Build a simple weighted decision matrix, score each option, and tell me where the result is close enough that judgement, not the maths, should decide.
```

**146 · Get to the root cause**
_Why it helps: Fix the cause, not the symptom._

```
Here is the problem on the surface: [describe].
Walk me down the five whys to a likely root cause, and tell me which step in the chain is the assumption most worth checking.
```

**147 · Scan the situation**
_Why it helps: Strengths, gaps, openings and threats at a glance._

```
Help me scan [situation or decision]: our real strengths, honest weaknesses, the openings worth taking, and the threats worth watching.
Keep each to a few sharp points, no padding.
```

**148 · Break it to first principles**
_Why it helps: Rebuild your thinking from what is actually true._

```
Help me think about [problem] from first principles.
Strip away what everyone assumes, name what we actually know to be true, and rebuild a fresh approach from there.
```

**149 · Map the stakeholders**
_Why it helps: Know who matters and how to handle them._

```
For [project or change], map the stakeholders by how much they care and how much sway they hold.
For each group, suggest how often to involve them and the one message they most need to hear.
```

**150 · Put the strategy on one page**
_Why it helps: The whole plan, readable in a minute._

```
Here is everything about our plan: [paste].
Distil it onto one page: where we are, where we are going, the few moves that matter, and how we will know it is working. Cut anything that does not earn its place.
```


### V. Quirky, revealing, and a little bold

**151 · Assess my management style**
_Why it helps: A candid read on how you lead, and where to grow._

```
Based on everything you know about me from our conversations, assess my management style.
Name my likely strengths, my blind spots, and the situations where my style helps or hurts.
If web search is on, find how managers who describe a similar style talk about it on Reddit and in forums, and fold in what they have learned. Be candid, not flattering.
```

**152 · Roast my plan**
_Why it helps: Brutally honest feedback that finds the flaw early._

```
Here is my plan: [paste].
Roast it. No mercy, no flattery. Point straight at the weakest assumption, the thing I am quietly avoiding, and the most likely way it fails.
Then, in one line, give me the single fix that matters most.
```

**153 · Argue against my decision**
_Why it helps: Stress-tests a call before you commit to it._

```
I am about to decide [decision].
Play devil's advocate. Make the strongest possible case against it, with the counterarguments, the missing evidence, and the unintended consequences.
Genuinely try to change my mind.
```

**154 · What am I missing?**
_Why it helps: A second set of eyes on your blind spots._

```
Here is something I have been close to for a while: [paste the draft, plan, or email].
What blind spots, missing pieces, or unspoken assumptions should I consider before I move? Be specific, not general.
```

**155 · Tell me what I need to hear**
_Why it helps: The honest version, not the comfortable one._

```
On this situation: [describe it].
Tell me what I need to hear, not what I want to hear. Be direct and kind, and do not soften the part that matters.
```

**156 · The mash-up**
_Why it helps: Fresh ideas by colliding two unrelated worlds._

```
Combine [my field or problem] with [an unrelated field, for example hospitality, sport, or game design].
Pitch me three ideas that borrow something from the second world to solve a problem in the first.
```

**157 · The Socratic coach**
_Why it helps: Understand a topic by being asked, not told._

```
Teach me [topic] using the Socratic method.
Ask me one question at a time, build on my answers, and use plain first-principles thinking. Do not lecture. Lead me to it.
```

**158 · Name my biases**
_Why it helps: Catch the mental traps in your own thinking._

```
Here is how I am thinking about [decision or topic]: [describe it].
What are the most common cognitive biases and mental traps someone could fall into here, and which am I most likely showing? How would I correct for each?
```

**159 · The big-picture mirror**
_Why it helps: See your work life as an outsider would._

```
Based on what you have learned about me from our conversations, paint a big-picture snapshot of my working life right now.
What seems to be going well, what looks stuck, and what would an honest outside observer gently point out?
```

**160 · A memo from your future self**
_Why it helps: Borrow the perspective of hindsight, now._

```
Write me a short memo from myself one year from now, having handled [current challenge] well.
What did I stop doing, start doing, and stop worrying about? Make it specific, and a little tough-loving.
```


### W. Working with your connected tools

**161 · Find it across my Drive**
_Why it helps: Stop hunting through folders. Ask, and it fetches._

```
Search my connected Google Drive for [what you need, for example the latest board deck or the Q3 budget].
Show me the most likely files, tell me which is newest, and summarize the one I confirm.
```

**162 · Brief me from my calendar**
_Why it helps: Walk into the week already knowing what it holds._

```
Look at my connected calendar for the coming week.
Give me a short briefing: the meetings that need preparation, the ones I could decline or shorten, and where my focus time has been squeezed.
```

**163 · Catch me up on a thread**
_Why it helps: The story so far, without the scroll._

```
Using my connected mail, find the thread about [topic or sender].
Summarize what has been agreed, what is still open, and what is waiting on me. Then draft my reply.
```

**164 · Pull the latest numbers**
_Why it helps: Live figures from the real file, not a stale paste._

```
From my connected sheet called [name], pull [the figures you need].
Lay them out simply, flag anything that moved sharply, and tell me what looks worth a closer look.
```

**165 · Cross-check two documents**
_Why it helps: Catch the gap between what two files actually say._

```
Compare these two connected files: [file A] and [file B].
Where do they agree, where do they conflict, and which numbers or claims do not line up? List the differences plainly.
```

**166 · Draft from the real file**
_Why it helps: Work from the source, so nothing is invented._

```
Open my connected file [name] and use only what is in it.
Draft the [email, summary, or update] I need from it. Do not add facts that are not in the document, and flag anything that seems missing.
```

**167 · My inbox, triaged**
_Why it helps: See what truly needs you, and what does not._

```
Look through my connected inbox from the last [day or week].
Group what you find into needs my reply, needs my decision, can wait, and can be ignored. Draft quick replies for the easy ones.
```


### X. Handing whole tasks to Cowork

**168 · Turn this folder into a report**
_Why it helps: A pile of notes becomes a finished document._

```
In Cowork, read everything in this folder: [point it at the folder].
Write me a clear [one-page summary or report] with the key points, the decisions, and the open questions. Show me your outline first.
```

**169 · Tidy and rename these files**
_Why it helps: A messy folder, sorted while you do something else._

```
In Cowork, look at the files in this folder.
Suggest a clean, consistent naming pattern, then rename them to match and group them into sensible subfolders. Show me the plan before you change anything.
```

**170 · Build the weekly metrics pack**
_Why it helps: The same report, every week, without you touching it._

```
In Cowork, take the numbers from [source files] and fill in my template at [template].
Produce this week's metrics pack, highlight what changed from last week, and write a three-line summary at the top.
```

**171 · Reconcile two lists**
_Why it helps: Find what is missing, doubled, or out of place._

```
In Cowork, compare these two lists or spreadsheets: [A] and [B].
Find the items that appear in one but not the other, the duplicates, and the mismatches. Give me a clean reconciled list and a note on what you changed.
```

**172 · Summarize a stack of documents**
_Why it helps: Read once, by the machine, not five times by you._

```
In Cowork, read these documents: [point to them].
Give me a single summary that pulls out the common themes, the disagreements between them, and the three things I most need to know.
```

**173 · Prepare my meeting pack**
_Why it helps: Walk in prepared, with everything in one place._

```
In Cowork, gather what I need for my meeting about [topic]: the relevant files, the last notes, and the open actions.
Build me a short pack with an agenda, the key background, and the decisions we need to make.
```

**174 · Work through a batch of replies**
_Why it helps: Clear a backlog of similar messages in one pass._

```
In Cowork, here is a set of [messages or requests]: [point to them].
Draft a reply to each in my voice, keep them short and warm, and flag any that need my personal attention rather than a template.
```


### Y. Building small tools as artifacts

**175 · A decision tracker I can click**
_Why it helps: A living record of every call and its reasoning._

```
Build me an artifact: a simple decision tracker.
Each entry has the date, the decision, the owner, the reasoning, and a status. Let me add, edit, and filter entries. Keep it clean and easy to read.
```

**176 · A meeting-cost calculator**
_Why it helps: Turn an hour and a room into a number that ends waste._

```
Build me an artifact that calculates the cost of a meeting.
I enter the number of people, their rough hourly cost, and the length. It shows the total, and the yearly cost if the meeting is weekly. Make it quick to adjust.
```

**177 · A one-to-one prep card**
_Why it helps: Walk into every one-to-one ready, not winging it._

```
Build me an artifact: a one-to-one prep card.
For each person I add, I can note wins, concerns, things to follow up, and growth areas, and it lays them out as a clean card I can glance at before the meeting.
```

**178 · A simple team dashboard**
_Why it helps: The two or three numbers you watch, in one place._

```
Build me an artifact dashboard showing [the few numbers you track, for example open tasks, this week's wins, and blockers].
I enter the numbers and it shows them clearly with simple visuals. No clutter, just what I check each day.
```

**179 · A prioritization tool**
_Why it helps: Sort a long list into what matters now._

```
Build me an artifact that sorts tasks by impact and effort.
I add items and rate each on impact and effort, and it places them on a simple grid and tells me what to do first, schedule, delegate, or drop.
```

**180 · A quick training quiz**
_Why it helps: A game that drills a process better than a memo._

```
Build me an artifact quiz that teaches my team [the process or policy].
Five to eight questions, a score at the end, and a plain explanation after each answer. Make it quick and a little fun.
```

**181 · A budget-scenario calculator**
_Why it helps: See the effect of a change before you commit to it._

```
Build me an artifact that models [the budget or plan].
I enter the key inputs, and it shows the outcome and what happens if I change one of them. Let me compare two scenarios side by side.
```


### Z. Working inside Projects

**182 · Set up my manager Project**
_Why it helps: A workspace that starts every chat already knowing you._

```
Help me set up a Project to run my management work.
Tell me what to put in the instructions, which files to add as knowledge, and how to structure it so every chat inside it starts with my full context.
```

**183 · Load my context into a Project**
_Why it helps: Stop re-explaining yourself in every new chat._

```
I am setting up a Project. Interview me about my role, my team, my goals, and how I like to work.
Then write the Project instructions and a short context file I can add to its knowledge.
```

**184 · A Project for one big initiative**
_Why it helps: Keep everything for a major effort in one room._

```
I am leading [the initiative]. Help me set up a dedicated Project for it.
List what belongs in it: the brief, the plan, the key documents, the stakeholders, and the decisions. Suggest how to keep it current.
```

**185 · Keep a decision log in my Project**
_Why it helps: Old calls never get relitigated, because they are written down._

```
Inside my Project, set up a simple decision log.
Give me a format with the date, the decision, the reasoning, and who was involved, and remind me to add to it. Review it with me each month.
```

**186 · Brief me from my Project**
_Why it helps: Your whole world, summed up on demand._

```
Using everything in this Project, give me a current briefing.
What is on track, what is stuck, what decisions are pending, and what should I pay attention to this week.
```

**187 · A shared Project for my team**
_Why it helps: One source of truth the whole team can work from._

```
Help me design a Project I can share with my team.
What instructions and shared files should go in it, what should stay private, and what simple rules keep it useful rather than messy.
```

**188 · Spring-clean my Project**
_Why it helps: Keep the workspace sharp, not cluttered._

```
Review the contents and instructions of this Project.
Tell me what is out of date, what is redundant, and what is missing, and propose a tidied-up version of the instructions and knowledge.
```


### AA. Routines that run on a schedule

**189 · A Monday-morning briefing**
_Why it helps: Start the week informed, automatically._

```
Help me set up a routine that runs every Monday morning.
It pulls my week's calendar and open actions and gives me a short briefing: priorities, meetings to prepare, and anything slipping. Tell me how to schedule it.
```

**190 · A Friday wrap-up**
_Why it helps: Close the week with a clear record, hands-off._

```
Set up a routine for late Friday.
It summarizes what got done this week, what slipped, and what to carry into next week, and drafts a short update I can send to my own manager. Tell me how to schedule it.
```

**191 · A weekly one-to-one prep**
_Why it helps: Never walk into a one-to-one cold again._

```
Set up a weekly routine that prepares my one-to-ones.
For each report, it gathers recent notes and open items and drafts a short prep card. Walk me through scheduling it the day before my meetings.
```

**192 · A monthly report, drafted for me**
_Why it helps: The monthly report starts itself._

```
Set up a routine that runs at month end.
It pulls the month's numbers from [source] into my report template and drafts the summary, ready for me to check and send. Show me how to schedule it.
```

**193 · A recurring inbox digest**
_Why it helps: A tidy summary instead of a noisy inbox._

```
Set up a routine that runs each morning.
It scans my connected inbox and gives me a digest: what needs a reply, what needs a decision, and what can wait. Tell me how to schedule it and keep it private.
```

**194 · A quarterly review nudge**
_Why it helps: The big-picture review that actually happens._

```
Set up a routine that runs at the start of each quarter.
It walks me through reviewing my goals, my team's progress, and what to change, using my Project for context. Tell me how to schedule it.
```


### BB. Agents and subagents

**195 · Plan a multi-step task for an agent**
_Why it helps: A clear plan before any work begins._

```
I want an agent to handle [the multi-step task].
Before doing anything, lay out the steps in order, what each one needs from me, and where you will pause for my approval. Then we begin.
```

**196 · Brief an agent properly**
_Why it helps: Set it up to succeed, like a good new hire._

```
Here is the task for you to run as an agent: [describe].
Here is what a good result looks like: [definition of done]. Work only from the material I give you, show your steps, flag anything uncertain, and stop for my review before anything lands.
```

**197 · Split a big job across subagents**
_Why it helps: Break a sprawling task into parts that each get done well._

```
This job is large: [describe it].
Break it into clear parts that could each be handled by a separate subagent, say what each one owns, how they hand off to each other, and how you will pull the results together.
```

**198 · A research agent with checkpoints**
_Why it helps: Deep research you can steer, not a black box._

```
Act as a research agent on [the question].
Work in stages, sources, then findings, then a recommendation, and check in with me at the end of each stage before continuing. Cite where each claim comes from.
```

**199 · One agent drafts, another checks**
_Why it helps: Built-in quality control between draft and final._

```
For [the task], use two roles.
One drafts the work. A second reviews it as a sceptical checker, looking for errors, weak claims, and anything unsupported, and lists what to fix. Show me both the draft and the review.
```

**200 · Review an agent's work before it lands**
_Why it helps: The final human gate, every time._

```
You have finished [the task] as an agent.
Before I sign off, give me a short summary of what you did, the decisions you made, anything you were unsure about, and the two or three things I should double-check myself.
```

