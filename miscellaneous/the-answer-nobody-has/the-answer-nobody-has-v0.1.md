# The Answer Nobody Has

### A root cause analysis you have never caught being wrong is one you cannot trust. So plant the cause yourself, hide it well, and see who finds it.

**Author:** Jesper Karlsson / Otrobonita AI Labs
**Document Version:** 0.1
**Evidence status:** measured — on our own benchmark, made by our own generator. No independent party has measured any of it.

<!--
DRAFT 0.1 — NOT PUBLISHED. Open points for the author are marked "AUTHOR:" in
comments like this one. Search for that word before anything moves to final/.
-->

---

## If you read one section, read this one — the short version

A loan agent at a bank starts refusing good customers on a Tuesday afternoon. By Wednesday somebody asks the question that has been asked after every failure since the first factory: why? An analysis tool reads the traces and answers within seconds. The policy release at 14:02 did it. The answer is fluent, it cites evidence, and it carries a confidence figure.

Nobody in the room can say whether it is true. The policy release is real, and it did land at 14:02. So did a model canary, a latency spike in the identity check, and a stale feed from the credit bureau. One of them caused the refusals. The others only stood nearby. The tool has named one, and the only way to check it is to do the whole investigation again by hand, which is the work the tool was bought to remove.

This is the condition of root cause analysis for AI agents today. The tools give answers, and some vendors publish accuracy figures above ninety per cent. But a real incident comes with no answer key, so a real incident can never grade the tool that explains it. You learn how sure the tool sounds. You do not learn how often it is right.

There is an old way out, and other trades have used it for a long time. A laboratory is sent a blood sample whose content the sender already knows. A test suite is given a program with a bug put in on purpose. A data centre has a server switched off by a script to see what the operators do. In each case somebody builds a situation where the truth is known beforehand, hides it, and watches.

We built that for agent traces. **Rootplant** makes an ordinary working day in a company run by agents, plants one fault in it where it does not show, plants innocent events beside it that look guilty, and writes the answer on a separate sheet. Then we gave those days to our own analysis engine, the **Examiner**, and kept making them less familiar. On the days it had practised on, the best version named the planted cause first in 84 of 100. On new days with the same kinds of fault, 74. On kinds of fault nobody had shown it, 58. On a second such set, built and scored by sessions that had never seen the engine, 36. On a third, 19.

The central claim, stated precisely:

> **An accuracy figure for root cause analysis is a fact about a pair: the analyser and the faults it was tested on. It says nothing about faults the analyser's builders had not seen.** The only way to learn that second number is to plant causes you already know, hide them honestly, and keep some back.

This paper does not argue that automated root cause analysis is useless, and it does not argue that ours is good. Our figures come from our own generator, which is a model of the world that we wrote ourselves, and that is a real weakness which section 8 takes up. A planted fault is not a production incident. It is the only kind of incident that can be marked.

> If you have never tricked your AI, you do not know what it knows. You know what it says.

---

## 1. A short history of asking why

The question is old. The method is about a century old, and for most of that time it was a method for people.

**Five times why.** Sakichi Toyoda's rule at Toyota was to ask why until the answer stopped being a symptom. The machine stopped. Why? A fuse blew. Why? The bearing was dry. Why? The pump was weak. Taiichi Ohno made it part of the Toyota Production System, and it spread from there to every quality department in the world. It assumes that causes form a line, and that a patient person can walk it backwards.

**Fishbones and trees.** In the 1960s Kaoru Ishikawa drew the causes as a fish skeleton, so that a team would look at materials, machines, methods and people and not only at the first idea. In the same years the missile programmes needed something stricter. Failure mode and effects analysis came out of a United States military procedure of 1949, and it asks of every part: how can this fail, and what follows? Fault tree analysis came from Bell Laboratories in 1962, for the launch control of the Minuteman missile, and it works the other way: start from the disaster and draw every combination of events that could produce it. For the first time, causes had a formal structure that could be checked and calculated.

**The trained investigator.** In 1965 Kepner and Tregoe published *The Rational Manager*, which taught managers to compare what is failing with what is not, and to look for the change that separates them. That idea, that a cause is a difference, is still the core of most automated analysis.

**The doubt.** Then the systems grew past the method. After Three Mile Island in 1979, Charles Perrow argued in *Normal Accidents* that tightly coupled systems fail through interactions that no single cause explains. James Reason drew the Swiss cheese: an accident needs the holes in several layers to line up. In 1998 Richard Cook wrote that attributing an accident to a root cause is fundamentally wrong, because there is never just one. Nancy Leveson replaced the chain of events with a control structure. Medicine went the other way and made the investigation mandatory: from 1997 a hospital accredited by the Joint Commission in the United States had to carry out a root cause analysis after a serious event. In 2015 the method got its own international standard, IEC 62740.

**The machine joins.** Software took the practice over as the postmortem, and learned to write it without blame. Then the data changed. Google described its tracing system Dapper in 2010, and in 2019 two open projects merged into OpenTelemetry. A request could now be followed across a hundred services, and each step left a record. Judea Pearl's *Causality* had given the question a mathematics in 2000. With traces as data and causal inference as theory, tools began to answer "why" by themselves, and since about 2023 many of them do it with a language model that forms hypotheses and queries the telemetry.

Through all of it, one thing did not change. Every method produces an explanation, and none of them produces a mark for the explanation. Whether a five-whys session, a fault tree or a language model found the true cause was judged by the people in the room, afterwards, by whether it sounded right and whether the problem went away. As long as a person did the analysis, that was accepted, because a person can be questioned. Now the analysis arrives from software in seconds, for incidents nobody will investigate twice.

<!--
AUTHOR: section 1 is written from general knowledge. The fable folder holds
the history of Rootplant and the Examiner (now used in sections 3 to 5), but
nothing on the history of root cause analysis. The names, years and titles
above have not been checked against sources. Check them before publishing.
-->

## 2. Ninety-four and a half per cent of what?

Ask a vendor how often its root cause analysis is right, and you will get a figure. We surveyed the published ones in late November 2026. One vendor states 94.5 per cent and publishes no denominator, no evaluation set and no method. Another gives two different figures on two of its own pages. Several report shorter time to repair, which says that an incident was handled faster and nothing about whether the cause was right. We found no vendor that publishes how often its tool answers "I do not know", how often it names a cause when there is none, and how well its stated confidence matches its hit rate. We found no evaluation of any vendor by an independent party.

The public research is more modest. The reference benchmark for microservices, RCAEval, holds 735 cases with injected faults, and the best published method names the right service first in about 69 per cent of the hardest suite. For traces of AI agents specifically, the one larger benchmark we know, TRAIL, reports that the best model reaches 11 per cent joint accuracy. Between 11 and 94.5 there is not one technology that works unevenly. There are different questions, asked of different data, counted in different ways.

The reason is structural. To grade an answer you need the answer. Production incidents do not come with one: the postmortem that would supply it is written by people using the same tools, weeks later, and often ends with "contributing factors". So the tools are tuned on the incidents that were understood, which are the easier ones, and they are never marked on the rest.

An agent system makes this harder than a microservice system. Its steps are decisions and not only calls. A fault can travel as a value that is slightly wrong, with every status green. And much of the state that matters, a policy version, a cached feed, a model release, sits outside the trace of any single case.

<!--
AUTHOR: the vendor and benchmark figures are from the survey of 2026-11-27 in
Ordinance (docs/research/rca-vendors-2026.md). They were not re-checked
against the sources for this paper.
-->

## 3. Rootplant: plant it yourself

Rootplant is a generator of synthetic OpenTelemetry traces for systems of AI agents. Its tagline is its whole design: *causal traces with ground truth attached.*

You choose a business. There are three: retail credit decisions at a fictional bank, cold-chain freight routing, and medication order checking at a fictional hospital. Each has eight agents with tools, and four pieces of shared state that are updated on a schedule, such as a bureau feed, a sanctions list, a model release and a policy deployment. You choose one of 24 kinds of fault, a number of cases and a seed. Rootplant then produces a day of traffic, a few hundred to a few thousand cases, in which exactly one thing is wrong.

What leaves the generator is a **bundle**: a ZIP file with the traces in standard OTLP form, the scenario that made them, a manifest with a checksum of every file, and `ground-truth.json`. The answer key names the root cause, the chain of steps from the cause to the harm, the symptoms, every affected case, and the decoys, each with a sentence that says why it is not the cause.

Three properties matter more than the features.

**It is deterministic.** The same scenario and seed give the same bytes, on any machine, at any time. A result can therefore be repeated by somebody else, and a claim about a bundle is a claim about a file with a hash.

**It contains no AI.** Rootplant calls no model. The traffic is computed from a small causal world for each business: values follow from their causes, the fault is switched on, and the same day is replayed without it. A case counts as affected when its outcome differs between the two. The generator does not decide who was harmed. It measures it.

**The answer is attached, not embedded.** The key is a separate file. In a blind bundle, nothing in the telemetry names the cause: no attribute, no span name, no status, no event. A fair test hands the analyser the traces and the outcome to explain, and nothing else.

Rootplant runs in a browser with no server, and from a shell as the `rootplant` command, so that a script or an agent can make a whole set.

**A month of history.** Rootplant is a month old, and its history is mostly a list of ways to give the answer away. It began on 2026-11-01 as a request for a builder of fake traces, to make demonstration data for a new kind of observability. The name came the same morning, because you plant the root cause. So did the word "attached": the first tagline said "embedded", and it was dropped, because an answer that sits inside the data can be read and need not be found. The first design marked the causal chain in the traces themselves, and that became two modes: blind for testing, and annotated, behind a safety cover, for showing what causal evidence looks like. On 2026-11-15 the generator got a repository of its own, and its first commit message says what it was for: "Built with this very audit in mind." A built-in AI assistant had been taken out before that commit, so that the tool that marks other tools has no model in it to be asked about. The third business came on 2026-11-17. By 2026-11-25 there were 24 kinds of fault. On 2026-11-26 the causal worlds became the way every bundle is made. On 2026-11-30 the generator got its command line, and on the same day we found that no bundle said which version of the generator had made it. Every manifest said "unversioned", so nobody could say afterwards which commit had made a scored set. The command now stamps its commit into every manifest. The tool that proves others honest had to be checked the same way.

<!--
AUTHOR: this paragraph is from the fable folder (draft-1.md and the notes of
the chats). Several of its details are marked "from memory" there: who wrote
the first commit message, the reason for removing the assistant, and the
order of events around "unversioned". The dates are from Git history as the
notes cite it; they were not re-read from Git for this paper.
-->

<!-- [Figure 1 — One bundle: the traces go to the analyser, the answer key goes to the scorer, and the two meet only in the scorecard.] -->

## 4. How to trick honestly

Planting a fault is easy. Planting it so that finding it proves something is most of the work, and nearly every first idea we had gave the answer away.

**Do not let the shape tell.** In the first credit template, the fault made an applicant's income look wrong, and a wrong-looking income triggered an extra verification step. Every poisoned case therefore had one span more than a healthy one. You could find them by counting, with no causal reasoning at all. A review caught it the same day, and the rule that came out of it is: the presence of a step may never depend on the fault. The review's own repair linked each harmed case back to the root cause, which marked exactly the harmed cases. The fix was to make shared state its own small recurring trace, and to link every case to the state it read, harmed or not.

**Plant the innocent beside the guilty.** A real incident window is full of things that changed. So each bundle carries decoys: a model canary that shifts traffic in the same hour, a latency spike in the identity check, a policy redeploy with unchanged limits, a rise in delivery retries after the decision was already made. Each is correlated with the harm in time and each is innocent, and the answer key says why. An analyser that ranks by correlation will walk straight into them. That is the purpose.

**Hand in days with nothing wrong.** Some bundles are negative controls: the fault is inert, or the outcomes are shuffled so that no cause exists. The only right answer is "no cause found". A tool that cannot say that will invent one, and on a real day an invented cause sends people to fix something that was not broken. A harmless day is not taken on trust either: it is generated, its answer key is read, and it joins the set only if the key says that nobody was harmed.

**Keep some faults back.** This is the trick that matters most, and it is aimed at the builders as much as at the tool. An analyser that has been improved while its builders looked at twenty-four kinds of fault has learned those twenty-four. So there are three roles, and each has one thing it must not do. The builder writes new kinds of fault and makes a hidden set, and never reads the engine or a scorecard. The scorer runs the engine on the set, and never changes the engine or tells its builders more than totals. The improver changes the engine, and never reads a hidden set. A set is spent on the day the improver reads it. From then on it is practice material and is marked so.

**Then make it messy.** Clean synthetic traces follow their specification. Real ones lose links, drop fields and retry. The same days are generated again with that noise, and scored again.

None of this deceives the analyser in a way a real incident would not. Shapes do not tell in production, innocent changes do cluster around a fault, most days nothing is wrong, and the next fault is by definition one you have not seen.

## 5. What happened when we tricked our own

The Examiner is our analysis engine, described in the next section. All figures below are measured on our own benchmark, on bundles made by Rootplant, between 2026-11-29 and 2026-12-01. "Right" means that the component where the fault was planted is the first one the engine names. The figures from the contest version onwards are in the committed record of the Examiner, with a scorecard for each set. The scores of the starting point on the first two sets and of the other two contestants are from the scorers' reports of 2026-11-30.

**The starting point.** On 234 bundles from the credit business, the Examiner was right in 56 per cent. On 18 days with nothing planted, asked 36 questions, it named a cause 8 times.

**The contest.** We then set three AI coding agents the same task, apart from each other: Fable 5.2 in Claude Code, Gemini 4 Carbon in Antigravity, and Deepseek 4.1 in the Pi harness. The rules were short. Touch only the engine. Do not read the answer keys. Do not look at each other's work. Write no rule that knows a fault by its name. On the practice bundles, the entry of Gemini 4 Carbon reached 84 per cent with one false alarm in 36. The entry of Deepseek 4.1 reached 67; its branch was not kept, and it was not scored again. The session of Fable 5.2 had seen results by kind of fault before it started, so its run was not a clean one, and it is reported here with that said.

**New days, old faults.** Rootplant made 300 new bundles from unused seeds, in the credit business and in freight, which no entry had been tuned on. The Gemini entry scored 74 per cent against 56 for the starting point. The gain was real and it carried to a second business. The Fable entry, which had gained on the practice set, scored 55 here: one point below the starting point.

**Faults nobody had planted before.** A new session, which was told that the test was blind and was not allowed to read the engine, wrote five new kinds of fault. On the 90 bundles that held one, the Gemini entry was right on 52, and the starting point and the Fable entry on 18 each. The result was all or nothing by kind. The starting point found one kind of the five in every bundle and the other four in none. The best version found two kinds entirely and one in part, and two kinds defeated every version. So the honest summary was not "58 per cent". It was "handles two and a half shapes of cause out of five".

**Then the hidden set was read.** In the night to 2026-12-01 the engine was given new readings for causes that no single value shows: a step that did not run, a value carried over from the case before, a value in the wrong field. They were written while looking at all three sets, the hidden one too. On that hidden set the engine went from 52 per cent to 91, and on the 300 new days from 74 to 92. Those are the largest figures in this paper and they are worth the least. Every bundle behind them had been read by the people who wrote the readings.

**The blind test.** So a second hidden set was made the same day: 189 bundles, 135 of them with a fault, five kinds that were new, all three businesses. A session that had never seen the engine built it, and another scored it. The new version was right on 49 of 135. The version it was built on was right on 48. The starting point was right on 32. A night of work that was worth 39 points on a set its authors had read was worth one bundle on a set they had not. No version passed the benchmark's own gate: the grade that is supposed to be right three times in four was right in 60 per cent at best, and every version gave a confident grade to a day with nothing wrong. Two of the five kinds were found by no version.

**The third round.** The second set was then read too, and became practice material. More was changed, and a third hidden set judged it: again 135 bundles with a fault and five kinds that were new, and this time the builder was given no list of families to choose from. The newest version was right on 26, which is 19 per cent, against 25 for each of the two versions before it. In 64 of the 135 the first component named lay somewhere on the true causal path, so the engine was often near and seldom exact. A plain ranking by correlation was right on none. The second grade was right in 49 per cent. Three of the five kinds were found by no version.

**Messy days.** With real-world noise added to the practice set, the contest version fell from 84 per cent to 48. Here something did hold. The handling of noise was written from a description of what the noise does, a lost link, a field left out, a call tried twice, and not from any answer. It was judged on sets made afterwards. On those, with kinds of fault that were known, the engine went from 41 per cent to 66 on one, and from 52 to 62 on the other. On the third hidden set with noise it was right on 21 of 105, against 17.

**What the failures had in common.** Every reading that failed blind had been written while looking at the bundles it was then scored on. Every change that held had been written from a description of a mechanism and judged on a set made afterwards. The same lesson came three times in three days.

**The first stranger.** On 2026-11-27 the Examiner read, for the first time, traces from a real chain of agents that Rootplant had not made. It found nothing. It took the first word of a step's name as the component, and the real system wrote its names in the other order, so nine agents collapsed into one. No planted day could have shown this, because the generator and the engine had been written by the same hands.

Read in order, the figures are 84, 74, 58, 36 and 19. The engine did not get worse between them. By every measure its builders could see, it got better each time. What changed was how much of the test its builders had seen.

<!--
AUTHOR: sources, and three things to decide.
Sources: Ordinance, docs/architecture/08-examiner.md (sections of 2026-12-01)
and examiner/bench/2026-12-01/, both committed (last change bf5e60f);
docs/research/future-improvements.md; the fable notes for 2026-11-27 and for
the contest. Ordinance is a private repository, so a reader cannot open these.
(1) The first hidden set: the scorer's report gives the Gemini entry (commit
f528c00) 52 of 90, which is 58 %. The committed scorecard of commit 00376c0
gives 52 %, which is 47 of 90. The paper uses 52 of 90 for the contest and
"52 per cent to 91" for the night after. Confirm that these are two commits
and not one figure written two ways.
(2) Not in a committed scorecard: the starting point's 56 % and 8 of 36, the
Deepseek entry's 67 %, the Fable entry's 55 %. They are in the scoring
reports and the fable notes only.
(3) The builder of the first hidden set is not named above. The fable notes
say it was Deepseek in the Pi harness, in a new session: the same model
family as one contestant. Section 8 says so without naming it. Decide whether
to name it. The sessions that built and scored the second and third sets, and
the one that improved the engine on 2026-12-01, are not named anywhere I
could read.
(4) Ordinance's own text says of the tables of 2026-12-01 that no figure of
them belongs in product text, and that the blind tables are the measure. This
paper prints both, and says which is which. Confirm that a whitepaper may.
-->

## 6. Ordinance and the Examiner, briefly

**Ordinance** is the product this work serves. It is agent observability and governance for management: one picture of a company's agents, what they cost, what they produce, where they drift from their mandate, and why a number moved. Engineers keep their tracing tools. Ordinance reads the same OpenTelemetry stream and answers in the language of the people who are responsible for the business. Its promise includes a cause for each incident, and that promise is the reason any of this had to be built.

**The Examiner** is the engine inside Ordinance that answers the causal question. Traces go in, and a **Finding** comes out: the cause, the chain, what was ruled out, the size of the effect and a grade for how strong the evidence is. It is not one method. Five engines read the same day in five ways: one ranks what rises and falls together, one reads who called whom, one looks for the moment something shifted, one measures time, and one asks whether the harm would have happened without the candidate. An arbiter combines them and sets the grade.

Five of its rules come directly from the argument of this paper:

- "Not found" is a valid answer. An engine never invents a cause to fill a result.
- A language model may reword a Finding. It never chooses the cause.
- An engine gets the traces and the outcome to explain. Only the benchmark reads the answer key.
- No engine becomes a default until it beats the plain correlation baseline on planted faults.
- A grade is a promise that is counted. The highest grade must be right in 90 per cent of its Findings and the second in 75, and a benchmark run fails when it is not. On faults it had not seen, no version of the Examiner has yet passed.

Ordinance and the Examiner are proprietary. What is open is the part that lets anybody check a tool like them.

## 7. Rootlab: the open part

A test that only its owner can run is an advertisement. So the instruments are published as **Rootlab**, an open source monorepo at [github.com/otrobonita-studios/rootlab](https://github.com/otrobonita-studios/rootlab). Rootlab is upstream of Ordinance and does not depend on it: nothing in it imports, names or links to the engine it was first used against.

| Folder | What it is | Status |
|---|---|---|
| `schema/` | The bundle format: JSON Schemas for a scenario, an answer key, an index of a set, a template and the taxonomy of faults, with the format specification | Published |
| `rootplant/` | The generator of this paper: the browser app and the `rootplant` command | Published |
| `rootproof/` | The scorer: runs an engine on bundles, compares what it names with the answer key, and writes a scorecard. An engine joins through a small adapter | Planned, not built |
| `datasets/` | Manifests of the published development sets, and a description of the sets that are kept back | Published; no set is listed yet |

**Licence.** Code, schemas and the format specification are under the Apache License 2.0. The published datasets are synthetic and under CC BY 4.0. The names Rootlab, Rootplant and Rootproof and the Rootplant logo are not licensed: anybody may fork the code and publish it under another name, and may say that a tool reads or writes Rootplant bundles.

**Two kinds of dataset.** A development set is published. Its bytes go to Hugging Face, and the repository keeps a manifest: the version of Rootplant, the seed, the exact command and the hash of every file, so that anybody can make the set again and compare. A held-out set is never published, because a set that engines can see stops measuring them. The repository holds only its description and a hash that is published before the set is first used, so that it can be shown later that the set was not changed. To get a score on it, you will send your engine's answers and nothing else, and get a scorecard back. A set that has been public once counts as seen. When a newer held-out set replaces an older one, the older one may be published for practice. This is section 4's "keep some faults back", written as the rules of a repository.

From PowerShell, in the repository root:

```powershell
cd rootplant
npm ci --ignore-scripts
npm run rootplant -- list faults --template credit
npm run rootplant -- generate --template credit --fault stale_cache --seed 31 --traces 200 --out bundles
```

What we hope people do with it, in order of how much it would help:

1. **Score your own tool.** Make a set, give your analyser the traces and the outcome, and compare with the key. Publish the hit rate together with the false alarms on the negative controls. Until Rootproof exists, the comparison is yours to write; the answer key is one JSON file with a published schema.
2. **Ask your vendor to be scored.** A bundle is a file with a hash. A vendor can run it and state the result.
3. **Write faults we have not thought of.** The format is open so that somebody else can be the one who keeps something back from us.
4. **Tell us where the generator is unrealistic.** Every such report is a fault in our own test.

<!--
AUTHOR: this section follows the files of the local rootlab folder as they
were on 2026-12-02 (README, NOTICE, TRADEMARKS, PROVENANCE, AGENTS,
datasets/, rootproof/README). On that day the local folder had no commit, and
the repository at the address existed but was private (a visitor who is not
signed in gets "not found"). Before publishing, make it public and pushed,
check that the address opens for a stranger, that
the table's Status column is still true, and whether a first development set
is on Hugging Face (the README names the user "otrobonita").
-->

## 8. What this does not show

**The generator is ours.** The causal worlds were written by people, the same people who build the engine. A pass says that the engine did better than the baselines on this data. It does not say that it works on real traffic. The first real chain of agents proved that within a day.

**Synthetic is not real.** Planted faults are single causes with a clean chain. Section 1 ended with fifty years of argument that real accidents are not like that. A planted fault tests whether a tool can find a cause when there is one. It cannot test what a tool should say when there are six.

**The numbers are small and all-or-nothing.** A set of 135 bundles with five kinds of fault is five experiments, not 135. We report counts so that nobody reads a percentage as more than it is.

**Blind is a discipline, not a property.** During this work the summary of a hidden set was pasted into the conversation of a contestant. Its commits were a day old by then, so its score stood, and it was taken off the scoring. The builder of the command line ran two commands in the folder of a hidden set before it noticed where it was, and said so at once. A blind test stays fair only when what somebody has seen is said out loud.

**The builders were not strangers to each other.** The first hidden set was written by a new session of the same model family as one of the contestants. On 2026-12-01 the session that built a hidden set and the one that improved the engine ran on the same model. A set from another model is a harder test, because it does not share the improver's idea of what a fault looks like. So the 19 per cent may still flatter the engine.

**Twenty-four is not the world.** Each time new kinds of fault were written, the score fell. There is no reason to think the fall has ended.

The recommendation is the same for us as for anybody who buys or builds such a tool:

1. Do not accept an accuracy figure without its denominator, its data and its false alarms.
2. Test on days where you know the answer, and make sure nothing but the cause can give it away.
3. Include days with nothing wrong.
4. Keep some kinds of fault back from the people who build the tool, and report that figure beside the other.
5. Improve the tool from a description of a mechanism, never from the answers of the set that will judge it.
6. Prefer a tool that says "I do not know" to one that never does.

---

## About This Paper

Disagreement is the point. If part of this is wrong — and some of it will be — the author would rather hear it than not.

Cite as Karlsson, J. (2026). The Answer Nobody Has. Otrobonita AI Labs. otrobonita.com/whitepapers

License Creative Commons Attribution 4.0 (CC BY 4.0). Share it, quote it, argue with it — attribution is all that is asked.

### The authoring team

- **Jesper Karlsson** — concept, thesis, ideas, structure, and accountability for every final call.
- **<model list>** — drafting support, fact-checking, handling of uncertainty and counter-evidence, independent critique, and adversarial review.

<!--
AUTHOR: the model list is yours to fill. If a model that drafted this paper
is also one of the three contestants of section 5, say so here in one line:
a reader should know that a contestant helped to write the account of the
contest.
-->

Written in 2026.
