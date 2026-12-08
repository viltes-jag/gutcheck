# Kill Idea

**ISM MNG304 · Topic 10 Hackathon · Challenge I1: Going abroad on a hunch**

Gen Z founders often pick their first foreign market because of a TikTok trend or a friend who lives there, and then keep spending even when the signals say no. Kill Idea helps a young Lithuanian start-up **choose** and **test** its first foreign market, both before and while it spends money there.

## How it works
1. **Start-up and gut:** name your brand, type what you sell (with a closest category for scoring), a positioning (budget, mid, luxury) and a budget. Then rate countries by gut feeling only; you can add your own countries and score them yourself.
2. **Gut vs Data:** the app scores the same countries with PESTEL and Porter's Five Forces and shows the gap: "Your gut says UK #1. The data says #5." Every score is visible and editable.
3. **SWOT → TOWS:** opportunities and threats come from the chosen market's scores. Crossing them with your strengths and weaknesses produces four strategies.
4. **Rumelt check:** checks live whether your plan is a good strategy (diagnosis, guiding policy, coherent actions) or a bad one (fluff, goals only).
5. **Test and kill switch:** test with innovators and early adopters (Rogers). Set kill signals before spending, log weekly results and get a SCALE / PIVOT / KILL verdict. Trying to continue against your own signals opens an escalation-of-commitment warning. "What surprised us" notes show emergent vs deliberate strategy (Mintzberg).
6. **Decision card:** a one-page summary you can print or save as PDF.

## Course models inside the app
| Model | Where the user sees it |
|---|---|
| PESTEL | Gut vs Data screen: data score and evidence panel per country |
| Five Forces | Gut vs Data screen: industry toughness sliders per country |
| SWOT → TOWS | SWOT→TOWS screen |
| Rumelt: good vs bad strategy | Strategy check screen |
| Rogers: diffusion of innovations | Test & kill screen: adoption curve |
| Mintzberg: deliberate vs emergent | Test & kill screen: planned vs learned |
| Escalation of commitment | Test & kill screen: verdict and override warning |

## Tech
One static `index.html` (HTML, CSS, vanilla JS). No backend, no login, no API keys. Data stays in the browser (localStorage). Hosted on GitHub Pages.

Market scores are indicative estimates prepared for the class demo (Dec 2026), not professional advice. Users can edit every score.
