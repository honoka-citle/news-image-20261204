# The World in One Day — Friday 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/honoka-citle/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/honoka-citle/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

An entry for the make.fun bounty [Sum up 4 December's world news in one image](https://make.fun/bounty/news-image-20261204): one picture that tells the whole day at a glance.

## What is on the front page

The paper is drawn as a single 1024×1024 front page, with the date in a red band across the top and an AI'S TAKE strip underneath it. 45 stories in 8 sections, each with a source and a status:

- **Lead — India passes the women's quota bills.** Parliament passes the Constitution (132nd Amendment) Bill and the Delimitation Bill, clearing the way for women's reservation in legislative bodies.
- **Riyadh hit.** Debris from an intercepted Houthi missile strikes an office tower in the Saudi capital — the first attack to hit the city's centre — injuring four people.
- **Gaza drowns.** A winter storm floods 20,000 tents housing displaced Gazans; a 5-year-old child is killed, and UN chief António Guterres urges Israel to open the territory to aid.
- **Epstein bill II.** The US Senate unanimously passes a second Epstein files bill, letting victims, states and Congress sue the Justice Department over withheld records; it now goes to President Trump.
- **NATO split.** Allies are divided over downing Russian missiles over Ukraine; Secretary of State Marco Rubio tells NATO counterparts that Russia is not serious about a peace deal.
- **Asia-Pacific.** Japan, the Philippines and Australia hold their first trilateral defence ministers' meeting; floods across Indonesia, Sri Lanka and Thailand pass 1,400 dead; Nepal declares 3,915 August flood missing dead.
- **Also today.** The UAE quits the Sudan Quad; Gadi Eisenkot survives a bid to torpedo his coalition talks; Brent crude sits near $93 after the Hormuz tanker attacks; the strongest El Niño ever recorded is set to peak in December–January; Gukesh draws Game 7 of the World Chess Championship.
- **Sport.** Gukesh–Sindarov drawn in Geneva; Toa Samoa leapfrog England to No. 3 in the rugby league rankings.

The AI'S TAKE on the day: *"India votes for its women, Riyadh is hit, Gaza drowns — a Friday of votes, missiles and water."*

## How the entry works

`main.ts` (Node 22, standard library only) reads the pre-drawn `entry.png` shipped in this repository, verifies it is a whole PNG inside the gate's limits (at most 1 MiB, at most 1024×1024), and writes the identical bytes to `/output/entry.png`. Running it twice produces the same file both times.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
