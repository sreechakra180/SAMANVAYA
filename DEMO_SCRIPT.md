# Demo script: SAMANVAYA: Community Scam Intelligence

Video: [watch the video](https://sreechakra180.github.io/project-videos/samanvaya/) (2:58, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | The problem, on the live app | Most fraud victims find out only after the money is gone. |
| 0:04 | The problem, on the live app | Samanvaya lets the next person check first: a phone number, a payment ID, a link or a whole message. |
| 0:11 | The problem, on the live app | This is the real app, running on this computer with sample reports. |
| 0:16 | Checking a phone number | I check a number that people have reported. |
| 0:19 | Checking a phone number | The answer is suspicious, and it shows why: how many people reported it, for which scam, and when. |
| 0:26 | Checking a phone number | Notice what it does not say. It does not call the number a scam. We will see why in the code. |
| 0:33 | Checking a message | You can also paste a full message. This one is a fake KYC warning with a payment link. |
| 0:39 | Checking a message | A small text model names the type of scam, and the app pulls out the link and the phrases that gave it away. |
| 0:46 | Threat map | Reports are also grouped by area, so a sudden rise of one scam in one city can raise an alert. |
| 0:53 | Architecture | Here is how a request travels. One FastAPI process serves both the React client and the API. |
| 1:00 | Architecture | Every value is first cleaned into one standard form, so spaces or a country code cannot hide a number. |
| 1:08 | Architecture | Two engines do the work. The trust engine scores reports with fixed rules. The text model only reads messages. |
| 1:15 | Architecture | Everything is stored in SQLite, in four small tables. |
| 1:20 | Stopping fake reports | The hard part is fake reports. Forty accounts could team up against one honest shop. |
| 1:26 | Stopping fake reports | So reports are grouped by source. The same person counts once. |
| 1:31 | Stopping fake reports | The same network within six hours also counts once. |
| 1:35 | The score | The score is one line of statistics. It starts low, and rises only with independent evidence. |
| 1:42 | The score | An open dispute adds weight on the other side. |
| 1:45 | Safe by default | And this is why the app said suspicious. Until a person approves the thresholds, no number can ever be called a known scam. |
| 1:53 | Tests | These rules are tested. One test sends forty friendly accounts against a bakery. Another sends twenty two from the same Wi-Fi. |
| 2:01 | Tests | A privacy test checks that a lookup never leaks personal data. All thirty seven tests pass. |
| 2:08 | Design choices | The first choice: rules, not a language model, decide the verdict. Every score can be explained and repeated. |
| 2:16 | Design choices | Second, reporters and their networks are saved only as keyed fingerprints. |
| 2:21 | Design choices | Third, a verdict needs a clear drop before it changes back, so it does not flicker. |
| 2:28 | What a reviewer should know | Now the weak points. The reported phone numbers themselves are stored in plain form, so the database must be protected. |
| 2:35 | What a reviewer should know | The text model scored one hundred percent, but on only three hundred and fifty examples. Do not expect that on real messages. |
| 2:44 | What a reviewer should know | And grouping compares every pair of reports, so a number with thousands of reports would become slow. |
| 2:50 | Closing card | Next steps: test on real messages, protect the stored numbers, and approve the thresholds with real data. |

<!-- detailed-video:end -->
