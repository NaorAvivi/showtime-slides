---
name: showtime-slides
description: Animated, funny slide decks in Hebrew or English. Use only when the user asks for showtime-slides or says to use it. When a deck or animation task could gain from it, just remind them that it exists.
---

# Showtime slides

Decks people look up from their phones for: every slide teaches one thing, the motion does the explaining, and the jokes land because they have a job on the slide.

The difference between this and "a deck with effects" is one question, asked for every slide: **what would someone understand from watching this move that they would not get from reading it?** If the answer is nothing, keep the entrance short and quiet.

## Order of work

1. **Get the brief.** Use what they gave: the assignment, who presents, who watches, how long. If they attached the task, list its points and make sure each one lands on a slide. Ask at most one question, and only if a wrong guess would waste the build.
2. **Make the real thing first.** If the topic is code, an app, a formula or data, build it, run it and take real screenshots. A real screenshot beats a drawing of one, and running it catches false claims before they reach a slide.
3. **Storyboard in a few lines.** For each slide: the one idea, what moves, why it moves. Mark one climax slide. Mark where jokes go.
4. **Create the deck from the Slides artifact type** when the session has it, and follow that type's own instructions for files, format and sending: they are newer than this skill and win where the two differ. If they asked for a PowerPoint file, say that most of this motion will not survive there, and offer the live deck beside it.
5. **Build in order**, cover first, so they can watch it grow.
6. **Look at moments in the middle of each animation**, not only the end (script below). Most bugs live at 40%: a corner peeking in early, a label covering text, two things landing at once.
7. **Look at the saved deck in the real viewer**, fix, and hand over.

When they send more pictures or ideas later, change only the slides involved.

## What makes motion explain

| The idea | The motion |
|---|---|
| Code produces a result | Each line types itself, and its piece of the result pops up right after |
| Something runs again and again | A highlight sweeps the lines, a dot travels back to the top, a run counter ticks |
| A value is lost or kept | Simulated cursor clicks, the variable's badge resets or grows, the page number follows |
| Two parts talk | Two characters; one speaks (bubble), the other answers, each nods when speaking |
| Something is blocked | It arrives, gets hit, a stamp slams, the error shakes |
| Old replaced by new | A line crosses the old one out, then the new one flies in |
| How to use an app | The app plays itself: cursor, typing, click, spinner, rows arriving one by one |
| Several equal items | They pop one after another, 120 to 160 ms apart |

A question slide followed by an animated answer slide wakes a class better than any effect. Ask, let them guess, then play it.

### Timing

- Entrance: 400 to 600 ms. Heavy object: 800 to 1100 ms. Gap between siblings: 120 to 160 ms.
- Typed line: about 600 ms, next line after a short breath.
- Everything the speaker needs is on screen within about 3 seconds. A joke may take 7, because nobody is talking over it.
- Give weight: start far or large, overshoot a little, settle. Three keyframes are enough.
- One loud thing at a time. After it lands, the slide is still, or has one quiet loop.
- Nothing flashes more than three times a second.

### Building blocks

Put these in the deck's shared CSS. The plain rule is the finished look, so stills, thumbnails and PDF are right; the start state lives only in the keyframes.

```css
@keyframes type { from { opacity: 0; clip-path: inset(0 100% 0 0); } to { opacity: 1; clip-path: inset(0 0 0 0); } }
@keyframes pop { 0% { opacity: 0; transform: scale(0.4); } 65% { opacity: 1; transform: scale(1.08); } 100% { opacity: 1; transform: scale(1); } }
@keyframes flyl { 0% { opacity: 0; transform: translateX(-1100px) rotate(-14deg); } 70% { opacity: 1; transform: translateX(28px) rotate(1.5deg); } 100% { opacity: 1; transform: translateX(0) rotate(0deg); } }
@keyframes slam { 0% { opacity: 0; transform: rotate(-28deg) scale(3.2); } 60% { opacity: 1; transform: rotate(-9deg) scale(0.9); } 100% { opacity: 1; transform: rotate(-9deg) scale(1); } }
@keyframes shake { 0% { opacity: 0; transform: translateX(0); } 30% { opacity: 1; transform: translateX(-26px); } 45% { transform: translateX(22px); } 60% { transform: translateX(-16px); } 75% { transform: translateX(10px); } 100% { opacity: 1; transform: translateX(0); } }
@keyframes rise { 0% { transform: translateY(900px); } 72% { transform: translateY(-26px); } 100% { transform: translateY(0); } }
@keyframes hang { 0% { opacity: 0; transform: translateY(-120px) rotate(-14deg); } 45% { opacity: 1; transform: translateY(0) rotate(4deg); } 68% { opacity: 1; transform: translateY(0) rotate(-6deg); } 100% { opacity: 1; transform: translateY(0) rotate(-3deg); } }
@keyframes nod { 0% { transform: translateY(0) rotate(0deg); } 4% { transform: translateY(-16px) rotate(-2.5deg); } 8% { transform: translateY(0) rotate(0deg); } 12% { transform: translateY(-11px) rotate(2deg); } 16% { transform: translateY(0) rotate(0deg); } 100% { transform: translateY(0) rotate(0deg); } }
.type { animation: type 600ms linear both; animation-delay: var(--d, 0s); }
.pop { animation: pop 550ms ease-out both; animation-delay: var(--d, 0s); }
.stamp { transform: rotate(-9deg); animation: slam 500ms ease-in both; animation-delay: var(--d, 0s); }
```

Set the order with `style="--d:1.2s"` on each element. To give one object an entrance and a loop, nest two boxes: the outer enters, the inner loops with a later delay.

**Dramatic zoom** onto a point (nx, ny) of a W×H picture: inside a frame with `overflow:hidden`, jump to `translate((W/2-nx)*k px, (H/2-ny)*k px) scale(k)`. Use near-instant jumps with holds between them (k = 1.6, then 3), then ease back to 1. The hold is what makes it funny. Keep each translate under `(k-1)*W/2`, or the edge shows.

**Self-playing demo:** a small sandboxed embed with its own script, pinned exactly over a real screenshot of the same screen. Start and end every loop on the finished state, so a still or an export shows a full screen. In it, honour `prefers-reduced-motion` by drawing the finished state.

**Water, packets, confetti:** draw one SVG over the slide and move small shapes along paths. Park each shape off the canvas and put its real position in the path, or stills show them piled in one spot. Put falling confetti behind the photo and the words.

## Jokes and pictures

**Give every picture a job.** Do not paste it in a corner. Ask what the person or object in it could *be* on this slide: the function that answers, the guard that blocks the query, the adviser who read the manual, the team on the same version. The joke then repeats the lesson, and that is why it feels natural and not forced.

**Blend it in.** Cut the subject out and give it a white sticker edge (script below), let it overlap a card or come up from behind one, match the deck's colours, and give it a prop from the deck: a tag, a bubble, a stamp. A plain photo works as a tilted polaroid with a short caption.

**Set-up, then punchline.** The strongest laugh takes two slides: a plain, serious one ("And finally, seriously."), then a click that breaks it. Copy the serious slide's words under the first frame of the next, so that the flood or drop swallows them.

**Spread them out.** About one joke in three slides, the biggest last. Leave the hardest explanation without one. When they want more than that, say so once, then respect their call.

**Whose picture.** The laugh should be with someone.
- Do not add, animate or polish a picture that humiliates real people, or that mocks an ethnic, religious or other group, also when it is edited or "only a joke". Say so in a sentence, and offer the same scene with drawn characters or with the topic's own parts (HTML, CSS and JavaScript bowing to the framework).
- With a crowded or political picture, take only the part that serves the slide, and tell them what you left out.
- Do not name or guess who is in a picture. When a private person gets a big moment, remind them once to check that the person is fine with it.
- Pictures made with AI can carry the prompt, or a real name, as hidden alt text. Read it, and write a plain description in its place on pictures you add.

## Look

- One dark, one light, two bright accents. Change the full background between slides, so each one feels new, and keep the accents' meanings the same throughout.
- A display face with character for headings, a clean face for text, a mono face for code. Headings huge, text little, everything readable from the back row.
- Vary the layout. Three equal cards in a row is the look of a deck nobody designed.
- Vary the transitions, with one kind for "same topic" and a bigger one for "new part". Where two slides share an object, keep it in the same place in both.

## Hebrew and other right-to-left decks

- Set the slide's direction to right-to-left, and write children in reading order.
- Keep code, commands and lists of numbers in their own left-to-right block. Inside a Hebrew sentence, brackets and commas jump to the wrong side, so write a function's name without its brackets or give it its own line.
- Arrows and pinned positions do not mirror by themselves: "next" points left.
- Fonts with good Hebrew: Rubik, Heebo, Assistant for text; Karantina, Secular One, Suez One for headings. No letter-spacing and no italics.
- Check for a last line with a single word, and shorten the sentence.

## Script: moments from the middle of the animation

For slides you wrote yourself in this session. It lays out the chosen moments side by side in one picture. The deck's web fonts and its connectors do not load here, so headings can look wider than they are: judge motion and timing here, and line breaks and arrows in the real viewer.

```python
# frames.py PROJECT_DIR OUT.png IMAGES.json slide@ms,ms slide@ms ...
# IMAGES.json maps an uploaded picture's id to its local file: {"3d3b09...": "/path/photo.png"}
import sys, re, io, json, html, shutil, pathlib
from playwright.sync_api import sync_playwright
from PIL import Image
root, out, imgs, want = pathlib.Path(sys.argv[1]), sys.argv[2], json.load(open(sys.argv[3])), sys.argv[4:]
css = (root / 'deck.css').read_text()
base = '''*{margin:0}body{font:32px/1.2 sans-serif}body>section{width:1920px!important;height:1080px!important;overflow:hidden!important;box-sizing:border-box!important;position:relative;isolation:isolate}
aside{display:none!important}h1{font-size:96px}h2{font-size:64px}h3{font-size:44px}iframe{border:0}'''
def page(name):
    s = (root / 'slides' / f'{name}.html').read_text()
    s = re.sub(r'/_blob/(\w+)', lambda m: pathlib.Path(imgs[m[1]]).as_uri() if m[1] in imgs else '', s)
    s = re.sub(r'<x-embed style="([^"]*)">(.*?)</x-embed>', lambda m: f'<iframe style="{m[1]}" srcdoc="{html.escape(m[2], quote=True)}"></iframe>', s, flags=re.S)
    return f'<!DOCTYPE html><meta charset="utf-8"><style>{base}{css}</style><body>{s}</body>'
chrome = next((p for p in map(shutil.which, ('google-chrome', 'chromium', 'chromium-browser')) if p), None)
shots, tmp = [], pathlib.Path(out).with_suffix('.html')
with sync_playwright() as p:
    b = p.chromium.launch(executable_path=chrome, args=['--no-sandbox', '--allow-file-access-from-files', '--host-resolver-rules=MAP * ^NOTFOUND'])
    pg = b.new_page(viewport={'width': 1920, 'height': 1080}); pg.on('pageerror', lambda e: print('page error:', e))
    for w in want:
        name, times = w.split('@'); tmp.write_text(page(name)); pg.goto(tmp.resolve().as_uri()); now = 0
        for t in map(int, times.split(',')):
            pg.wait_for_timeout(max(0, t - now)); now = t
            shots.append(Image.open(io.BytesIO(pg.screenshot())).convert('RGB').resize((960, 540)))
    b.close()
sheet = Image.new('RGB', (1930, (len(shots) + 1) // 2 * 550), (90, 90, 90))
for i, im in enumerate(shots): sheet.paste(im, (i % 2 * 970, i // 2 * 550))
sheet.save(out); tmp.unlink(); print(len(shots), 'moments in', out)
```

Pick moments that can break: just before something enters, at its overshoot, when two things are close, and the end.

## Script: cut-out with a sticker edge

```python
# sticker.py IN OUT.png [output width in px]   needs: pip install "rembg[cpu]" opencv-python-headless
import sys, numpy as np, cv2
from PIL import Image
from rembg import new_session, remove
src, out = sys.argv[1:3]; im = Image.open(src).convert('RGB')
mask = remove(im, session=new_session('isnet-general-use'), only_mask=True).convert('L')
W = int(sys.argv[3]) if len(sys.argv) > 3 else im.width * 2
H = round(im.height * W / im.width); im = im.resize((W, H), Image.LANCZOS)
a = (np.array(mask.resize((W, H), Image.BICUBIC)) > 128).astype(np.uint8)
# extra parts the mask missed (horns, a hat, a table): cv2.fillPoly(a, [np.array(points, np.int32)], 1)
n, lab, st, _ = cv2.connectedComponentsWithStats(a); a = (lab == 1 + np.argmax(st[1:, 4])).astype(np.uint8)
pad = max(12, W // 45); q = cv2.copyMakeBorder(a * 255, pad, pad, pad, pad, cv2.BORDER_CONSTANT)
edge = max(9, W // 70) | 1
soft = lambda m, lo, span: np.clip((cv2.GaussianBlur(m, (0, 0), 1.8).astype(float) - lo) * 255 / span, 0, 255).astype(np.uint8)
ring = soft(cv2.dilate(q, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (edge * 2 + 1,) * 2)), 90, 80)
base = Image.new('RGBA', (q.shape[1], q.shape[0]), (251, 251, 254, 0)); base.putalpha(Image.fromarray(ring))
top = Image.new('RGBA', base.size); top.paste(im, (pad, pad)); top.putalpha(Image.fromarray(soft(q, 90, 90)))
Image.alpha_composite(base, top).save(out); print(out, base.size)
```

Look at the result on a dark and on a bright background before using it. The mask often drops the funniest part, such as horns or a prop, so trace those by hand. Hide a cut-off body behind a card or below the edge of the slide. If the model cannot be downloaded here, use the photo as a polaroid.

## Before you hand over

- Each point of the assignment is on a slide, and every claim about code was run.
- Each changed slide was seen in the middle of its motion and at the end, and in the real viewer.
- No text is covered, cut or lonely on its last line. Every slide still makes sense when nothing moves.
- Speaker notes exist, in words a person would say, with a cue where a joke needs silence.
- Before sending over a deck they can edit, compare it with your last version, and keep what they changed by hand.

Then tell them, briefly: what moves on which slide, what you assumed, what you could not check (usually the clicks in Present mode), and that they should run it through once in Present. PDF shows no motion, and PowerPoint loses most of it, so they should present from the link.
