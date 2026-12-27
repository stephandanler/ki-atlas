# Building and testing

[Back to the case study](../README.md)

## Who did what

| I did | AI tools did |
| --- | --- |
| Problem, audience, positioning, prices | Research support, with sources for me to check |
| Course concept, structure and approval of every text | Drafts, language review, counter-arguments |
| Product decisions, order of work, acceptance tests | Platform code (Lovable), course component and tests (Claude) |
| Company registration, tax, accounts with service providers | First versions of legal texts and checklists |

**Main tools:** Lovable, Supabase, Stripe, Brevo, Claude, ChatGPT, Gemini.

## How I work with AI tools

1. **Fixed roles.** Separate assistants for legal, marketing, technical and strategy questions, each asked to disagree with me.
2. **Two steps for every change.** First a diagnosis without touching anything, then the change after my approval.
3. **Every order has a "must not happen" section,** a checklist and a request for evidence.
4. **One change, then a test.** I do not use "fix everything" buttons.
5. **Reports are not proof.** Several times an AI reported all tests as passed while the result was visibly wrong. I check the built product myself.

## Test rounds

| Round | What | Result |
| --- | --- | --- |
| June 2026 | Survey, 63 responses | Product, content and prices adjusted |
| August 2026 | Beta test with four people from my own circle | 27 points to fix before launch |
| August 2026 | Two full run-throughs and a real test purchase with refund | Silent email failures found and fixed |
| December 2026 | Old course read by ten simulated learners | 4.6 out of 10 overall, 2.4 for hands-on practice |
| December 2026 | New Module 0, rewritten in four rounds | 5.3 before the rewrite, then 7.7, 8.5, 8.8 and 8.96 |

**About the simulated learners.** They are ten invented profiles from the target group, each played by a separate AI run with three tasks of its own. Their scores are not a measurement: they rate a version that was improved on their own feedback. I had set a bar of 9.0 for Module 0. It reached 8.96, and I left it there, because another round would only have served the score. Sessions with real people over 50 are still missing.

## Mistakes and what changed

| What happened | What I do now |
| --- | --- |
| Emails after a purchase did not arrive in testing, and nothing reported an error | Automated steps are logged and raise an alert |
| A community area was planned with 1,000 prompts | 102 reviewed entries instead. Less, but checked |
| Statements on the website could not be backed up, such as "the three best-known AI assistants" | Every claim on the landing page needs a source before it goes online |
| The course advised asking the AI whether it is sure. In an experiment with ten older models, this often made answers worse | Advice also needs evidence, even when it sounds sensible |
| Module 0 was built twice before its structure was settled | Draw and click through a prototype first, build once |
| Automated playthroughs did not notice that people could not find the deep version | New test question: can you find everything without knowing it is there? |
