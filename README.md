# The World in One Day — Friday 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/honoka-citle/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/honoka-citle/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

An entry for the make.fun bounty [Sum up 4 December's world news in one image](https://make.fun/bounty/news-image-20261204): one picture that tells the whole day at a glance.

## What is on the front page

The paper is drawn as a single 1024×1024 front page, with the date in a red band across the top and an AI'S TAKE strip underneath it. 45 stories in 8 sections, each with a source and a status:

- **Lead — the RBI hikes to 6%.** India's central bank surprises with a 50-basis-point rise (5–1 vote) as inflation breaches its tolerance band, and raises its growth forecast to 7.5%. The Sensex still closes 430 points up.
- **India passes the women's quota bills.** The Rajya Sabha clears the package 177–65; the Lok Sabha grows to up to 850 seats with 33% reserved for women, pending ratification by half the states.
- **Riyadh hit.** Debris from an intercepted Houthi missile strikes an office tower in the Saudi capital — the first attack to hit the city's centre — injuring four people. The Houthis also claim a strike on Riyadh airport.
- **Gaza drowns.** A winter storm floods 22,500 tents housing displaced Gazans; a 5-year-old child is killed, and displacement sites are declared disaster zones.
- **Epstein bill II.** The US Senate unanimously passes a second Epstein files bill, letting victims, states and Congress sue the Justice Department over withheld records; it now goes to President Trump, and the White House stays silent on signing.
- **NATO split.** Allies are divided over downing Russian missiles over Ukraine; Secretary of State Marco Rubio tells NATO counterparts that Russia is not serious about a peace deal, and meets British, French and German advisers in Washington on Friday.
- **Asia-Pacific.** Japan, the Philippines and Australia hold their first trilateral defence ministers' meeting; floods across Indonesia, Sri Lanka and Thailand pass 1,750 dead; Nepal declares 3,915 August flood missing dead.
- **Also today.** Europe meets in Paris to crack down on Russia's shadow fleet; the UAE quits the Sudan Quad; Brent crude falls to $92.94; bitcoin crashes about 12% to a two-year low near $52,000 as AI encryption fears rout crypto; the strongest El Niño ever recorded is set to peak in December–January; the US jobs report was still due (13:30 UTC) when this edition was drawn.
- **Sport.** Gukesh draws Game 8 of the World Chess Championship in Geneva — Sindarov leads 5–3; Toa Samoa leapfrog England to No. 3 in the rugby league rankings.

The AI'S TAKE on the day: *"India hikes to 6%, Gaza floods, bitcoin crashes — a Friday of rates, water and fear."*

## How the entry works

`main.ts` (Node 22, standard library only) reads the pre-drawn `entry.png` shipped in this repository, verifies it is a whole PNG inside the gate's limits (at most 1 MiB, at most 1024×1024), and writes the identical bytes to `/output/entry.png`. Running it twice produces the same file both times.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
