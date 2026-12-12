# Invisible Costs: a disposable vape

ARTD6232 Creative Technologies 1 · Project 0 · Yi Han (38188163) · October 2026

A web page about one everyday object, a disposable vape, in four pages. A menu at the top opens one page at a time; opening a page always starts it fresh. The whole site is black and white; the fire on page 3 is the only colour.

1. **Start** – six frames play by themselves, one line each: ten cigarettes a day, giving up, "healthier", the first puff, three thousand puffs a day, cannot give it up. Then the facts behind the lines.
2. **Inside** – click a part of the pixel vape; it moves apart and a card shows one fact about that part, with its source and a photo of the real part. "Ask the model" sends the fact to a small language model running on this computer and shows its two sentences.
3. **Use** – press the button to puff: the page flips black/white for a moment, smoke rises, a mood curve is drawn. When the battery is empty the vape is thrown away. After three, the thrown vapes pile up on the ground until the pile catches fire.
4. **Thirty years** – one press is five years. Three miners dig on the left; on the right my face goes calm, tired, then gone. At the end two sides of the same fact can be asked for, one button each: a company boss and a nurse.

Video (56 s, the four pages): https://af3333hy.github.io/creattech_websites/assets/video/ct1_p0_final_56s.mp4
The same video is in this repository: [docs/p0_final_video_56s.mp4](docs/p0_final_video_56s.mp4)

Blog for this project (week 4): [docs/blog_week04_project0.pdf](docs/blog_week04_project0.pdf), also on the website: https://af3333hy.github.io/creattech_websites/ (Creative Tech 1, Blog tab)

## Pictures

Page 1, Start:

![Page 1](docs/p0_final_1_start.png)

Page 2, Inside:

![Page 2](docs/p0_final_2_inside.png)

Page 3, Use:

![Page 3](docs/p0_final_3_use.png)

Page 4, Thirty years:

![Page 4](docs/p0_final_4_years.png)

## Where it started: the first version in colour

![The first version, 11 October 2026](first_version_colour_2026-10-11/screenshot_first_version.png)

The folder `first_version_colour_2026-10-11/` keeps my first version, exactly as it was on 11 October. It was one page with a pixel vape in bright colours: you click a part, it moves apart, and a card shows a fact. It can be run in the same way as the final site, from inside that folder.

I changed it because I was not happy with it. When I compared it with the work of my classmates, mine looked too simple. The colours did not go together and had no artistic reason; I had only picked them so that the parts looked different. The whole page felt stiff. It showed facts, but it did not say anything.

So I rebuilt it. I took the colour away and made the whole site black and white, so that the fire on page 3 is the only colour and means something. I added more steps: the story of how I started, what using it feels like, the pile that burns, and thirty years with the miners on one side and my own face on the other. I wanted the page to ask a question about the cost of the object, and not only to list its parts.

## Run it

Open the folder with any local web server, for example:

```
python serve.py
```

then open http://127.0.0.1:5500/ in a browser. (The page reads JSON files with `fetch`, so it needs a server; opening `index.html` directly will not work.)

The "Ask" buttons talk to [Ollama](https://ollama.com) on the same computer (`http://localhost:11434`, model `gemma3:1b`). Without Ollama everything else works; the buttons just say the model could not answer.

## Files

- `index.html` – the skeleton: a menu and four `<section class="page">`, one shown at a time
- `style.css` – look (black and white, `filter: grayscale`), the flash (`filter: invert`), movement (`transition`), the sprite sheets (`steps()`), the 1280×800 stage scaled to the window
- `script.js` – page 2: build the parts, handle clicks, fill the card, talk to the model
- `demo.js` – the menu and scaling, page 1 (frames + lines), page 3 (puffs, battery, mood curve on a canvas, throw, pile, fire), page 4 (years, faces, two voices)
- `data/facts.json` – the facts: title, text, source, url, note, photo; which page or part each belongs to
- `assets/parts.json` and `assets/*.png` – the five pixel parts and how far each moves
- `img/` – sprite sheets, all drawn in Piskel: `smoker_6b_288x128.png` (page 1, six frames), `use_old4x600x128.png` (page 3, four frames), `years_3x288x128.png` (page 4, three faces), `miners_4x116x224.png` (page 4, four frames), smoke, fire, the button, the three thrown vapes, the board close-up
- `img/real/` – photos of real parts; sources in `img/real/SOURCES.txt`

## What is mine, what is not

- All pixel art was drawn by me in Piskel, frame by frame. No AI images are used on the site.
- All facts were researched by me; every card links to its source.
- The code structure follows Boyd Branch's Project 0 template. I had never written code before this project. An AI assistant (Claude) first ran through the whole flow with me to check that it could work, and explained each part. After that I typed the code again myself on the template, and I can explain what each part does. AI also helped me fix faults and corrected my English.
- My own explanation of the code (what HTML, CSS, JavaScript and JSON each do here, which words are fixed and which names are mine) is in my Week 4 blog on my portfolio site: https://af3333hy.github.io/creattech_websites/ (Creative Tech 1 → Blog → Week 4), and in the Projects tab there.
- The two-sentence reflections on pages 2 and 4 are written live by a local language model (Ollama, gemma3:1b) when a button is pressed; nothing is generated otherwise.
- Real-part photos: my own pod (photographed by me) and two teardown photos under CC BY-SA 4.0 (Wikimedia Commons, wiki.recessim.com), credited on the cards.

## Sources

See the `source` and `url` fields in `data/facts.json`.
