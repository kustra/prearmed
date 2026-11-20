Read @Prearmed.md first: it holds the core idea behind this repository.

The specification in `spec/` says what Prearmed does; start at `spec/README.md`. A change in behaviour changes the specification in the same commit, and a test names the claims it verifies by their IDs.

Prearmed is licensed under Apache-2.0, which gives no warranty. So a text never says that Prearmed "promises", "guarantees" or "ensures" something. It says what Prearmed does, in the plain present: "Prearmed sends an error alert at once".

# Before designing or implementing

These rules come before the agent's own convenience and speed.

**Ask, don't assume.** When something about intent, architecture or requirements is unclear, ask the user before writing. When it seems clear only because of an assumption, tell the user the assumption first, and ask if another answer would change the design. A decision that the specification or the code already holds counts as such an assumption when the user may never have looked at it.

Example: the specification had the recipients of the alerts as parameters of the CloudFormation template, so changing them meant updating the stack. Every scheduled alert held a copy of the recipients, and the user asked that a change of the recipients reach those copies. The design for that was built on the stack update, and it was written three times. Only then did it come out that the user had always taken the recipients for settings of the running service, changed with no update of the stack. The design was thrown away.

**Suggest a better way.** When a request looks materially worse than an alternative, say so briefly before carrying it out, as a pair programmer would. Material means a real risk, technical debt or much wasted work, not a preference of style. Then carry out the request as it stands, unless the user answers otherwise. Say so even when a rule of the project seems to forbid the alternative, and name that rule, because the agent may read the rule more strictly than the user means it.

Example: in the same case, the request was to rewrite every scheduled alert whenever the recipients change. The alternative was to keep the recipients out of the alerts and to read them when an alert is sent. The agent saw the alternative and said nothing, because `Prearmed.md` says that as little of Prearmed's code as possible runs at alert time, and the agent read that as none. Several review rounds later a question of the user's led to the alternative, and the user chose it and accepted code at alert time.

# Composing technical English texts

These rules apply to every English technical text, such as documentation, code comments and commit messages.

The goal: a reader new to the subject understands, in a single pass, the text's core idea, the one thing they must leave with. The core rule: the reader never meets a concept before it has been introduced. Most rules below follow from the core rule. Where following a rule literally would make a text harder to read, the goal wins.

## Before writing
- Decide who the reader is: what they already know (for example, the domain and the platform) and what is new to them (the subject). Explain only what is new.
- Decide the core idea. Then plan the order in which the reader needs the concepts that lead to it. Outline that order as a chain of concepts, not a list of facts.
- If the request lists points to cover, treat the list as a checklist of content, not as the text's structure.

## Order: build the reader's understanding step by step
- Put why before how, the core idea before the details, and the whole before its parts (the platform before its services, the system before its components).
- A subject's setting is the environment it lives in, such as a platform. State the core idea in one plain sentence that would hold in any setting. The concepts the core idea needs come before it.
- For a text that describes a product or a system, this sequence usually works. Drop the steps that do not apply:
  1. what kind of thing the subject is;
  2. why it exists: the problem it solves or the principle it stands for;
  3. the core idea;
  4. the subject's setting;
  5. the mechanism that realizes the core idea in that setting;
  6. edge cases;
  7. how to get the product or system;
  8. how to use it;
  9. the licence and similar facts.
- Reserve the opening "The core idea is …" for a core idea of the whole project. A project has one or two such ideas. Any other text, such as one file of a specification, still states its core idea early and in a sentence of its own, and may emphasize a phrase of it, but does not announce it. In a file about health checks, write "The service answers every check from the state it finds at the moment it is asked", not "The core idea is that the service answers every check from the state it finds at the moment it is asked".
- A judgment is a conclusion: that something works well or badly, that it is simple, that it is safe. Put it after the facts that it rests on, word it as what follows from them, and limit it to the case at hand. A text about a service that keeps each alert in a schedule of its platform said: "A schedule carries an alert well, and it keeps everything else badly." Placed before its reasons, that reads as a verdict on schedules. The reasons come first: a schedule's content can be read only one schedule at a time, and a schedule takes no conditional write. Then the conclusion: "So a schedule does not suit the data that the service lists and updates."

## Introduce every concept before using it
- Use no term specific to the subject before introducing it, unless the same sentence defines it. A concept needs no introduction when it is implied by the kind of thing the subject is: a text about a heartbeat service need not introduce heartbeats or alerts. When unsure whether a concept is implied, introduce it.
- A concept of the reader's domain needs no introduction either. When it has an established name there, use that name and say where the concept applies to the subject. In software engineering, design patterns, vulnerabilities, anti-patterns and consistency models have such names. Do not describe the concept in place of naming it, and do not explain it: the text is not a textbook. Use the name also when unsure whether every reader knows it, because a reader can look up a name and cannot look up a description. Not "AWS writes a schedule whatever it held before, so two writers of one schedule can undo each other", but "A schedule can only be replaced whole and offers no locking, so concurrent writes to one schedule are a race condition, of the kind called a lost update."
- Do not repeat the platform's documentation. Of a part of the platform, such as one of its services, say what the subject uses it for and why it fits that use, not what it is or how it works. Not "Amazon DynamoDB is the AWS service that keeps small items in a table. It hands out one item by its name, or many items with one request", but what the subject keeps in the table, and why a table fits: it takes conditional writes, which the subject needs.
- Make a definition recognizable at a glance. The term gets a sentence of its own that says what the term names: "The store is the deployment's DynamoDB table." What the thing does for the subject, and why it was chosen, follow that sentence. A plain explanation may lead up to the sentence, but does not replace it. A term that only arrives in a clause at the end of a paragraph about something else, as in "Every deployment has one such table, and this specification calls it the store", is missed by a reader who looks for the definition.
- Watch for definite forms ("the job", "each job's") that assume the reader already knows the thing. Introduce the thing before the definite form.
- Introduce a new concept by its role: what it does or what it is for.
- When the reader could take two concepts for one, tell them apart at the first mention of either. A text that has both a diagnostic log and a record of events says at the log: "The log is not the proof that a job ran. That proof is the record."
- Before coining a term for a concept, explain the concept in plain words, and coin the term only if the text uses the concept again.
- Leave a common word its plain meaning. When the text needs a narrower thing, give that thing a name of its own. Not "in this text, 'the alert' never means an error alert", but "alert" for every alert, with "missed-heartbeat alert" and "error alert" as its two kinds.

## Sentences
- Introduce at most one new concept per sentence. Two may share a sentence when neither is clear without the other.
- Give each sentence one main relationship between its concepts, such as what does what or what causes what. Split a sentence that makes the reader hold several clauses before it resolves.
- When a sentence does not say who does something, the reader assumes that the subject of the text does it, and that no one has to ask for it. So wherever someone else does it, or has to ask for it, say who. In a text about a service, "A failed message is sent again later" reads as if the service sent it again unasked. If an operator has to send it, write "A failed message waits until an operator sends it again". In "alerts are sent through a channel" the reader's assumption is right, so the sentence can stay as it is.
- Keep the core idea's sentence free of edge cases and exceptions. They get their own sentences, after it.
- Give an abstract statement about the subject a concrete case, right next to it. "An optional feature can give up a property" is abstract. "An optional record of the heartbeats is stored at a cost, so a deployment with it has an idle cost" is its case.
- When statements depend on a course of events, show that course once as a timeline: a list of the events in order, with what the system does at each. A sentence that folds the events into one leaves out what happened on the way. "A job that fails, falls silent and then reports another error has been failing all along, so its return sends no error alert" does not say that two alerts went out before the job's second report. A timeline does: "02:00, the job reports an error: error alert. 04:10, the alert time comes: missed-heartbeat alert. 06:30, the job reports an error again: no alert."
- In a statement about the subject, do not use an absolute ("nothing", "nobody", "never", "always") where a plain word says the same: write "optional", not "nobody has to use it", and "is not a recovery", not "is never a recovery". Keep the absolute for a statement whose point is that it has no exception: "The function never logs a key."
- Before stating that something is absent or not needed, read the sentence as a reader who doubts the product. If that reader would take the absence for a gap, say what does the work, or how little is needed. "Nothing has to notice that the job stopped" sounds as if nobody were watching. "The alert that was already waiting reports the job, so as little of the service's logic as possible has to run" does not.

## Cohesion: each sentence picks up from the one before
- Put what the reader already knows at the start of a sentence and the new information at the end. A paragraph's first sentence is the exception: it may open with the new concept it introduces ("Jobs send heartbeats over HTTPS").
- Use one name for each concept, and each name for one concept only.
- Give each pronoun one unambiguous referent. When more than one is plausible, use the name.
- Each paragraph serves one purpose. Order the paragraphs as the steps of the argument.
- Never say one thing twice in different words. A sentence that adds something, such as the mechanism after the core idea or a concrete case after an abstract statement, is not a repeat. A repeat is a clause that can go without the loss of a fact. Look for one after a colon ("optional: the service works without it"), after ", and", and right after the core idea, where the next sentence sometimes only rewords it.
- Use connectives ("so", "because", "but") that show how sentences relate.
- Put a reason next to what it explains. This matters most when the reason tells what would happen otherwise. "The log is kept for 30 days. Left to itself, AWS keeps a log for ever." reads as two facts that conflict. "Left to itself, AWS keeps a log for ever. So the service limits it to 30 days." does not.

## Formatting
- Format as the request asks. When it says nothing, use the least formatting that serves the reader.
- Emphasis (bold or italics) marks the one or two phrases that carry the core idea. Bold may also open a list item or a paragraph, as a lead-in that names what it is about.
- A header is read on its own: in a table of contents, and by a reader who lands on its section. So it names its subject, and uses no pronoun or demonstrative ("they", "this way") whose referent is outside it. Not "What they say" or "How it is protected", but "What an alert says" and "How the record is protected".

## Revising
- After any edit, reread the whole text from the top as the reader would, not only the edited sentence. A local fix can break the order: moving a paragraph up can leave its terms undefined.
- When asked to move content or change what a passage says, rewrite every paragraph whose order or terms the change affects. Do not transplant sentences.
- A request to change only wording needs only the wording changed. If the reread finds a problem outside the request, report it instead of fixing it unasked.
- Ask two questions of every sentence: would the reader miss it, and is it in the right place, joined to its neighbours? Cut only a sentence the reader would not miss: shortness serves the goal but is never a goal itself.
- When someone reviews a text for you, ask for two things: what the text conveys, and where reading stalled (an undefined term, a jump, an unclear reference). A reviewer who can restate the facts may still have stalled.

## Reference texts: consulted in parts, changed for years
A reference text, such as a specification or a manual, has a second reader besides the one who reads from the top: a reader who arrives at one section with one question, without having read the sections before it. A reference text is also changed again and again over years, so a sentence about another part of the text is easily left behind. The rules above still hold for such a text, and these add to them.
- For the reader who arrives, a section whose statements hold only under a condition states that condition ("in a deployment without optional features"), and names the cases in which they do not hold. It does not explain an earlier concept again: it names the concept and links to the place that explains it.
- Point to the exact file, section or claim, by its name or ID and with a link. "Later files say" sends the reader through all of them.
- Do not make the text keep track of its own conventions by hand. A sentence that explains a special case of a convention ("this file's claims have no prefix, because …") is left behind when the convention changes: remove the special case, so that the sentence is not needed. A list that someone must keep up, such as a list of IDs that are no longer in use, is left behind too: have a script find what the list was for, here every mention of an ID that names no claim.
- Some lists cannot be derived and will grow, such as the channels through which a service sends its alerts. Keep such a list in one place, not in every place that speaks of its members. A statement about all the members links to the list and names none of them, and it neither counts them nor calls one of them the first. Not "alerts are sent in one of two ways, by email or by SMS", wherever sending comes up, but "alerts are sent through a channel", with a link to the list of channels.
- The same holds for a list that cannot be derived and is not meant to grow, such as the calls that a request makes. It still changes as the subject does, and a count of its items, or a second listing in another place, is then left behind. Keep the list in one place, and have every other place link to it without counting or repeating its items. Not "a heartbeat makes five calls, four to the store and one to the scheduler" wherever the cost of a heartbeat comes up, but one list of the calls that a heartbeat makes.

# Comments and commit messages

**Comments** (every language in the repo, scripts included). The default is to delete: a comment stays only if it earns its place, and is as short as it can be.
- **Never restate the code.** What a name, a type, a signature or a test title already says is not repeated; rename before explaining.
- **What earns a comment:** a decision and its reason, or a constraint the code cannot show — an ordering that matters, a platform trap, a bound the code relies on.
- **No history.** A comment describes the code as it is — never what it replaced, what was tried, or what "no longer" happens. A decision stands on its own merits; the past lives in git.
- **No plan documents.** Plans, task lists, review findings and anything else git does not track are volatile; code outlives them. A durable reference names an ID that the repository defines, such as a claim ID, never a line number.
- **Existing comments are no precedent.** Where surrounding code breaks these rules, do not imitate it; fix or delete the comments on the lines you touch.

**Commit messages** (every commit). The default is short: a headline, and a body only when it earns its place.
- **The headline** says in one line what changed, in the product's terms, not the files'.
- **Never restate the diff.** No list of files, functions, values or counts the diff already shows; no "update X and Y".
- **What earns a body:** context that could conceivably be useful to someone who reaches the commit through `git blame`. Usually this is the reason — the problem the change solves or the decision it makes, and why; a constraint the diff cannot show; or a deliberate omission.
- **No process.** The message says what changed, not how it was made: no agents, workflows, review rounds or finding counts, no test runs, no dead ends, no "as discussed", no scratch paths. Unlike a comment, a commit is history: it may say what the change replaces, and why.
- **Durable references only:** an ID that the repository defines, never a line number or anything git does not track.
- English, with the coding agent's Co-Authored-By trailer.

# Line width

- Markdown files have no maximum line width. Break lines wherever it is semantically reasonable.
- The same holds for commit messages, except the headline.
- Code, including comments, has a maximum line width of 120 characters.

# Error handling

**Never swallow an error silently.** Code swallows an error when it neither surfaces the error to the user nor recovers from it in a meaningful way. Logging the error does not surface it.
- Challenge whether swallowing is appropriate. It is appropriate only when all three conditions hold: the operation that failed is non-critical or diagnostic, the product works correctly without it, and the error cannot become persistent in a way that silently degrades the product.
- An error that is transient now but could become persistent, for example by failing every heartbeat, fails the third condition. It needs escalation: surface the error to the user once it becomes persistent.
- Every place that swallows an error carries a comment that explains why the error is safe to ignore.
