# Here Be Ink: provenance you can walk through

*Thesis, 22 November 2026; Part 2 added 23 November. Every figure comes from this repository's [LOG.md](LOG.md) and [STATUS.md](STATUS.md). The hallway test planned for launch week has not been run.*

## What it explores

The page opens on my room as a photograph. You walk. At the doorway a pen line crosses the floor: the coastline, like the edge of charted land on an old map. Past it the world is drawn in ink: paper tone, hatched shadow, outlines that keep one width as you move. Turn round and the room is still a photograph. A map shows the survey from above, and a switch flips the drawn half between the ink and a plain grey filter.

The first screen states the rule: the photograph is what the camera measured; the drawing is what a model made up beyond it. It does not say where the line falls. Finding it is the walk.

Both halves are real data. The measured half is three slow passes of the room with a 360 camera, each at a different height. COLMAP placed the cameras, and a laptop GPU trained the result as 1.5 million Gaussian splats. The imagined half is a world that World Labs' Marble built from one 360 still taken in the middle of the room. I set the capture's scale from the door frame and aligned Marble's world to it. A Marble splat within 15 cm of a measured one counts as covered and is dropped; from 15 to 50 cm it is overlap; beyond that, imagined.

In the browser, Spark draws the measured splats as captured and the imagined ones as paper, with hatching fixed to their surfaces. A second pass renders depth, normals and a provenance flag, so pen outlines fall only where the flag says imagined. Where nothing was captured or imagined, a flat grey ("Not scanned" on the map key) stands in, so a hole in the capture cannot pass for paper.

## Why it matters

Generated worlds now extend real captures without a seam. From one still, Marble rebuilt my room closely enough that its walls, floor and ceiling coincide with mine on the alignment contact sheet. Past the door it added about 1.1 m of hallway, 3.8 % of its world, made of the same stuff as the room. Seen through the plain filter, that hallway has a door, a picture on the wall and a skirting board. Nothing in how it looks tells a visitor which part anyone saw.

A caption saying so would not survive a screenshot. A rendering style does: crop any frame of this page and the drawn part still says imagined.

That only holds if the style stops exactly at the border, so the border is where the claim is won or lost. On the real room, the design pass found the border unmistakable: the room a photograph, the doorway in crosshatch, the pen line round it.

## What it suggests

First, provenance can be carried by how a world is drawn rather than by what is written beside it. Here the border holds; the drawing does not yet. Judged at five views against the plain filter, the ink reads as a filter: one even cross-hatch over the whole doorway. Marble's door, picture and skirting lie flat on its walls, so they exist only in its colour, which the ink replaces with paper. And the scene's light runs straight down the hallway, so every wall facing the walker is equally unlit and gets the same tone. One more pass on the pen rules, all that the rules fixed before the capture allow, made it lighter, not a drawing. By those rules, the page ships with the finding stated and the ink shown. What would make it a drawing is the architecture, not the pen: edges and tone taken from Marble's own colour, or a draughtsman's light from over the shoulder.

Whether strangers find the border unaided is untested. The plan was three people who had not seen the page, walking it on their own phones within seven days of launch with both lines hidden; if two of the three could not say where the photograph ends, that was to be the finding. It has not happened, so this thesis makes no claim about it.

Second, "measured" has to be recorded when the capture is made; it cannot be read back from the result. The trained splat is mostly haze: only 1,857 of its 1.5 million splats are more than half opaque. A distance test counts haze as surface, so the first provenance pass called 99.6 % of Marble's world covered and found no border at all. A pipeline that kept, for each splat, how solidly the cameras saw it would make the coastline a fact rather than a judgement.

Third, on a phone the cost follows the splats drawn, not the splats loaded. On an iPhone 15 Pro the full room missed the 33 ms bar; capped at 200,000 splats drawn, the start view runs at 25 ms. Close views cost more, and the phone criterion, fixed before the capture, is read at the start view.

Part 2 asks what moves the line; its answer is the next section.

## Part 2: what moves the line

Part 1 drew one border. Part 2 asks what moves it. Marble was shown one photo of the room, then two, four and eight, each set cut from the same 360 still and holding the one before, and last the 360 still itself: one model against itself, one room, one camera point, before World Labs ends Marble on 8 January 2027. Each world was placed against the scan using only what its photos showed, and then every direction from the camera point was sorted: seen or imagined, and, where the scan says what is there, imagined right or imagined wrong.

One world could not be placed: the same four photos in Marble's reconstruction mode, which wants photos that overlap, built its world 13 cm from where they were taken. Two photos nearly went the same way. Of two plain end walls, colour could not tell the right pose from one turned a quarter round before either was fitted; once both were fitted, the turned pose fell well behind. The colour check had been scoring the winner after its fit but a rival before its fit, so I changed it to compare both after, which makes the check easier to pass; the change came after the failure, and the log says so. Even then the world fell just short, so I placed it by eye. The rule that a person who has looked may overrule the colour check was written before any world existed; the narrower grounds I held it to were written after the first ladder world had already failed that check, and before the two-photo world was generated.

Of the worlds that were placed, the share of the room each one invents falls as it is shown more: 96 % from one photo, 89 % from two, 85 % from four (two runs, a point apart), 72 % from eight (Marble takes eight photos only in its reconstruction mode, so that step changes the mode as well as the count), and 46 % for the 360 still, which was shown everything. That last figure is the instrument, not the model: in almost half its directions even the full world sits more than 15 cm from the scan, mostly where the scan itself is weakest. The ladder's steps are real; its floor is the scan.

What Marble invents mostly does not land where the room is. From one photo or four, about half of it falls within 30 cm of the real surface, and a minority within 15 cm. Eight photos invent less, but what they still invent, above and below their one band of views, lands right less often. Between two photos and four, the share that lands right barely moves, less than two runs of four differ from each other. Before any world existed I guessed that four photos would make most of the invention right. They did not.

These are this room's worlds, one camera point, one or two runs each; they are not a measure of Marble. Within that, the finding is plain: showing a model more of a room shrinks what it invents, but it does not make what it still invents true. The ink on the far side of the coastline should be read as a guess at every rung short of the full sphere. The page's ladder lets you step through it: seen in photograph, invented in ink, and, with the red pen on, the invention the scan contradicts.

## Numbers

- Camera positions placed: 141 of 149; reprojection 1.15 px (LOG, round 1).
- Training: 737 images, 30,000 iterations, 1.5 M splats, 31 minutes (LOG, round 2).
- Scale: door frame taped at 1.96 m high, 1.977 m in the model (+0.86 %) (LOG, round 2).
- Alignment, the fit for this room only: median 2.86 cm; colour check (each candidate pose scored against the 360 still's own views) 0.925 against 0.676 for the next pose (LOG, round 2). Pass bar: under 10 cm (STATUS).
- Split, with the doorway sealed at the door plane (media v3, 22 Nov): covered 96.1 %, overlap 0.03 % (657 splats), imagined 3.8 % (73,715); one coastline, 0.73 m, across the doorway (LOG, 22 Nov, the door seal). Before the seal, and in the film: 96.4 %, 0.7 %, 2.9 % (56,323), 0.60 m (LOG, round 2).
- Phone, iPhone 15 Pro, pixel ratio 2: full room 42 to 56 ms; lighter file, 323,000 drawn, 51 ms; capped at 200,000 drawn, 25 ms median and 27 ms p90 at the start view, 30 ms and 36 ms near a wall at 150,000. Bar: 33 ms (LOG, round 2 and 22 Nov; STATUS).
- The border: measured pixels carrying ink in one synthetic view, 60,767 with hatching weighted by a blurred flag, 0 when weighted by the flag under each pixel (LOG, round 0c).
- Outlines: 2 CSS px, measured 1.90 to 2.11 (STATUS, Gate S1).
- Design pass: the ink judged at five views against the plain filter; verdict filter, before and after one pass on the pen rules (hatch spacing 3 to 4 cm) (LOG, round 3).
- Marble: two drafts and two worlds, 3,300 credits ($2.64) (LOG, round 1).
- Part 2, the ladder: six worlds, 9,580 credits (about £6.13); five placed (one photo and two photos by eye; four photos, two seeds; eight photos), one not (four photos in reconstruction mode) (LOG, 22–23 Nov).
- Part 2, imagined share of the directions the scan can score, at 15 cm: one photo 95.6 %, two photos 88.9 %, four photos 85.5 % and 84.6 %, eight photos 72.4 %, the 360 still 46.4 %; the scan agrees with COLMAP's own points within 15 cm in 38 %, 51 %, 61 %, 67 % and 66 % of those views (LOG and STATUS, 23 Nov).

## One honest limitation

The line on this page is part measurement, part judgement. Because haze reads as surface, no opacity threshold placed the border on its own: I ended the measured world at the door frame, where the trained splat turns to fog. The splat holds almost no floor either, so the floor is set level through the door's corners rather than fitted. The automatic fit had leaned 19.6° onto the desk top, and every check passed it until a look caught it. The same haze flatters the alignment figure: against solid splats only, the fit is 7.6 to 14.9 cm, so the pose rests instead on the colour check and the contact sheet. Each call is logged with its reason, but they are calls.

## Credits

Imagined world generated with World Labs Marble (marble-1.1-plus) through the World API; re-rendered in ink by Studio Nephele. The ink is the page's own rendering, never drawn by hand. Spark renders the splats, LichtFeld Studio trained them and COLMAP placed the cameras.
