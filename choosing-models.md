# Choosing a model for each kind of work

Should one language model do all of ORION's work, or should each kind of work go to the model that does it best? Tests of three models at home in late December 2026 pointed to using several. Qwen Flash-Next did best on faults and on questions about my own systems. Muse 1.5 did best on mail and short questions, and DeepSeek Flash on builds that take hours. For everyday CAD parts a smaller model was enough once a script checked its work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/scores-by-work-dark.svg">
  <img alt="Scores in percent. Finding staged faults: Qwen 100, Muse 87. Questions about my own systems: Qwen 88, Muse 69. Short general questions: Muse 98, Qwen 58. Mail replies: Muse 75, Qwen 40. Checking a set of records: Muse 56, DeepSeek 38. Animated scene: DeepSeek 90, Muse 63. Hinged CAD part: DeepSeek 88, Muse 60." src="images/scores-by-work-light.svg">
</picture>

## Choices as of 30 December 2026

| Work | Choice | Main result | Status |
| --- | --- | --- | --- |
| Conversation and fault finding | Qwen Flash-Next | 15 of 15 staged alarms (Muse 13) | In use |
| Command review and outage cover | Smaller model on the storage server | About half a second per command | In use |
| Everyday CAD parts | The same smaller model with a checking script | 9 of 9 designs, but 0 of 3 hard ones | Installed 30 December |
| Mail replies | Muse 1.5 | 15 of 20 (Qwen 8, best cloud model 16) | Candidate |
| Coding up to 15 minutes | Muse 1.5 | 8 of 9 attempts (Qwen 3) | Candidate |
| Long builds and hard CAD parts | DeepSeek Flash | 90 of 100 on an animated scene (Muse 63), in three hours instead of 12 minutes | Candidate |
| Web research | Open | No fair test yet | Qwen for now |

A candidate did best of the three in its test but is not in regular use yet.

## Why Muse is not the main model

Muse was right in 39 of 40 attempts at short questions and Qwen in 23. Qwen keeps the main role because it did better on questions about my own systems and changed nothing in the practice faults marked as look only. In one of those Muse ended a database session.

On 30 December Muse also failed the entry test for a one-week trial. In the web page safety part it judged 7 of 10 pages correctly where 8 were required. Another 90 checks showed it was too cautious, rejecting safe pages but never accepting a harmful one. The pass mark was set beforehand, so the trial stays on hold.

## How the tests work

Within a test, every model gets the same task, instructions and tools. A script checks the finished files. Two AI reviewers, neither of them in the chart, then read the answers without knowing who wrote them. On pass-or-fail tasks a third settles disagreements.

Most tasks are repeated. The 40 short questions are 20 asked twice, the 20 mail replies answer ten mails, and nine coding attempts cover three assignments. The long builds had only one or two attempts and are the least certain.

In a repeat test on 29 December, Muse and Qwen each passed the scripted checks in at least 76 of 80 attempts. After the answers were read for false statements, Muse kept 66 and Qwen 26. Qwen had usually done the work but described it wrongly. Marks also depend on the reviewers. One group passed none of Qwen's 20 mail replies and another passed 8, so I compare scores only within a group.

One checker wrongly rejected a systemd service for listing dependencies on two lines, which systemd allows, so the model got the credit.

## A change that did not help

I gave Qwen more logs and my written procedures for fault finding. On 15 past alarms the new version found no more causes than the installed one, and both reviewers counted more false statements, so it was not installed.
