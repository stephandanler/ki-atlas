# KI Atlas: teaching AI to people who did not grow up with it

**A free German-language course that shows ChatGPT, Claude and Gemini side by side on everyday tasks. I researched the market, wrote the course, built the platform and launched it alone, without a programming background.**

[![Website](https://img.shields.io/badge/website-ki--atlas.at-1869C6)](https://ki-atlas.at)
![Status](https://img.shields.io/badge/status-live%20and%20free-1869C6)
![Language](https://img.shields.io/badge/course%20language-German-5f6b7a)

[![Tour of KI Atlas: the logo opens into the landing page, then comparison of three AI assistants, two course versions, free module and course map](images/tour.webp)](https://ki-atlas.at)

This repository is a case study: what I tried to solve, how I decided, what worked and what did not. It contains no source code.

## At a glance

| | |
| --- | --- |
| **Problem** | Many people over 40 meet AI at work and in daily life without anyone ever having shown them how to use it |
| **Product** | A written course for beginners: a free trial module and six modules, each in a quick and a deep version |
| **My role** | Sole founder: market analysis, survey, content, product, launch, company set-up |
| **Timeline** | Started in April 2026, launch on 29 August 2026, free for everyone since the December 2026 relaunch |
| **Main lesson** | Building was the easy part. Reaching people outside my own network was the hard part |

## Why I built it

I once tried to teach my grandmother to use Facebook and saw how quickly someone falls behind when nobody ever gave them instructions. In 2026 the same questions came up again in my family, this time about AI.

So I built a guide: in plain language, in writing, at your own pace, and useful from the first day, for an official letter as much as for a task at work.

## 1. Find the gap before writing a word

I compared existing offers on the same criteria: price, format, which AI tools they cover, and pace. Paid courses were mostly video and usually covered one tool. Adult education centres ran on fixed dates. Free videos were loose pieces.

**Decision:** three assistants, side by side, on the same everyday example. In writing, with no fixed dates.

## 2. Test the assumptions with a survey

In June 2026, before building the platform, I surveyed 63 people and analysed the 36 who wanted to hear about the launch separately from the rest.

![Survey results: uses, barriers and stated willingness to pay, interested respondents against everyone else](images/survey.png)

| What I learned | What I changed |
| --- | --- |
| The side-by-side comparison scored 8.2 out of 10 among interested people, although only 25% of them knew Claude or Gemini | It became the core of the product |
| 33% named data privacy as a barrier, more than any other | Privacy moved into the first module |
| 72% had at most 60 minutes a week | Every module got a quick version |
| 67% of interested people were still working | Positioned for active people over 40, not as a course for pensioners |
| Only 17% would pay €15 a month for a community | Planned price cut to €5 |

**The limit:** the sample came from my own network, and 73% had already tried ChatGPT. More in [market and survey](docs/market-and-survey.md).

## 3. Build it alone

I directed AI tools instead of writing code: accounts, payments, a protected course area, certificates, automated emails and the legal texts for selling to consumers in Austria and Germany. Two rules kept it under control:

- **Diagnose first, then change one thing, then test the whole path again.**
- **A success message on the screen is not proof.** In testing, purchase emails failed without any error. Since then, automated steps are logged and raise an alert.

Four beta testers from my own circle produced a list of 27 points before launch. More in [building and testing](docs/building-and-testing.md).

## 4. Launch, and the hard part

The launch was clean technically and quiet commercially. The survey said people would pay. It did not say how I would reach them.

- **Paid ads:** I estimated €60 to €160 of advertising per sale for a €49 course, so I did not run them.
- **Channels:** personal contacts, LinkedIn, Facebook, email and flyers. None took me far enough beyond my own network.
- **Discount:** a Christmas offer changed nothing. A lower price does not help when too few people see it.

On 12 December I set a rule: no sale by 24 December, and I stop selling. On 24 December I stopped, and made the course free instead of closing it.

## 5. Rebuild it as a free course

![Every module offers a quick version for practice and a deep version for reading](images/two-versions.jpg)

*The choice at the start of each module: a quick version to practise, a deep version to understand.*

Going free was also the moment to fix the product. I had ten learners with completely different simulated characters and life situations, played by AI, work through the old course. Each brought three tasks of their own that they wanted AI to help with. After completing the modules, they were able to fully solve 5 of the 30 tasks. The course explained a lot, but gave people almost nothing to do themselves.

The new version turns that around:

- **Practice first.** Learners improve a weak request step by step in a practice window with prepared answers, clearly labelled as such.
- **Try before signing up.** The free module needs only an email address. It plans a day trip in five steps, and you can simply watch first.
- **Sources for claims.** The deep version of Module 0 links to 39 sources.
- **An atlas you travel through.** The name became the design: each module is a place on the map.

![Course map with Module 0 open and Modules 1 to 5 marked as being redesigned](images/course-map.jpg)

*Status in December 2026: the free module and Module 0 (AI mindset) are open. Modules 1 to 5 (communication, information, organisation, texts and documents, choosing the right tool) are written and move into the new design one by one. The final exam and certificate follow.*

## What I take from it

1. **Test the channel before the product.** I tested the offer, the price and the content early. I tested reach last.
2. **Stated willingness to pay is not demand.** 81% of interested people said they would pay €50 or more. That was a reason to continue, not proof.
3. **Decide in advance when to stop.** A date and a number made a hard decision simple.
4. **Simulated users do not replace people.** Clicking through it myself, I found a navigation problem that ten simulated learners had missed.

**Next:** open Modules 1 to 5 one by one. Sessions with real people over 40 are still missing, and they matter more than another simulated round.

## Read more

| Document | Content |
| --- | --- |
| [Market and survey](docs/market-and-survey.md) | Competitors, method, results, bias |
| [Building and testing](docs/building-and-testing.md) | Tools, division of work with AI, test rounds, mistakes |
| [Decision log](docs/decision-log.md) | The main decisions, with reasons and outcomes |

## About

Built by [Stephan Danler](https://github.com/stephandanler), MSc in Management student at WHU Otto Beisheim School of Management, with a background in M&A.

**How AI was used:** Lovable generated the platform code. Claude worked as research assistant, editor, reviewer and coding assistant. I set the direction, made the decisions, tested the result and am responsible for it.

© 2026 Stephan Danler. Text and images may be linked and quoted with attribution. ChatGPT, Claude and Gemini are trademarks of their owners. KI Atlas is independent of OpenAI, Anthropic and Google.
