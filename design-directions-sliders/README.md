# Three design directions, then live sliders

Ask Claude Code for a page and you get one design. These four prompts get you three directions to choose from, then a panel of sliders on the real page so you tune the winner by hand.

Run on December 17, 2026 in Claude Code, one fresh session per prompt. The example is a landing page for Fernhill, a coffee roaster we invented for the video.

## The files

Download a file and open it in a browser. Each is one self-contained HTML file; the only outside request is for fonts from Google Fonts.

| File | What it is |
| --- | --- |
| [1-moodboard.html](1-moodboard.html) | After prompt 1: three directions side by side (Hedgerow, Batch Ledger, Shop Window) |
| [2-built.html](2-built.html) | After prompt 2: the page built in the Shop Window direction, on CSS variables |
| [3-with-sliders.html](3-with-sliders.html) | After prompt 3: the same page with the tuning panel. Press "Tune" in the corner and drag |
| [4-final.html](4-final.html) | After prompt 4: the tuned values made the defaults, panel removed |

`4-final.html` differs from `2-built.html` by four lines in the `:root` block:

```diff
-  --cobalt: #2438C9;
+  --cobalt: #6024C9;
-  --fs-hero: 92px;
+  --fs-hero: 116px;
-  --space-9: 104px;
+  --space-9: 72px;
-  --radius: 26px;
+  --radius: 10px;
```

## The prompts

Replace the parts in `<angle brackets>`. We filled them with Fernhill, the Shop Window direction, and the four things listed in prompt 3.

### 1. Get three design directions before anything is built

```
I'm building a landing page for
<your product, in one sentence>
Before you build anything, make one self-contained page, moodboard.html, with three clearly different design directions. Give each one a name, a colour palette, two fonts, and a small sample of the hero, a button and a product card, so I can compare them side by side. Use the same content in all three. Do not build the site yet.
```

### 2. Build the chosen direction on CSS variables

```
Build the landing page in index.html using this direction from moodboard.html:
<direction name>
Plain HTML and CSS. Put the colours, type sizes, spacing and corner radius as CSS variables at the top of the file, and use those variables everywhere so one change updates the whole page.
```

### 3. Add a slider panel to tune the design by hand

```
Add a small tuning panel to index.html that opens from a "Tune" button in the corner and does not cover the main heading. Give it a slider, with its current value shown, for each of these, changing its CSS variable live as I drag:
<the things to tune, for example heading size, section spacing, corner radius, hue of the main colour>
Add a "Copy values" button that copies the current values as CSS variable lines I can paste back to you, and show the copied text in the panel.
```

### 4. Paste the values back

```
Here are the values I settled on:
<the lines the Copy values button gave you>
Make them the defaults in index.html and remove the tuning panel.
```

## Notes

- One name was changed by hand after the run. The third direction came back with a name that matched a real coffee chain, so it is "Shop Window" in these files.
- At phone width the page's own layout starts the heading at 56px and the section spacing at 72px, so the sliders start from those values there.
- One run of each prompt. Your three directions will be different from ours.

## Credit

The slider idea comes from Y Combinator's Design Review episode [YC's Head of Design Shows You How To Design With AI](https://www.youtube.com/watch?v=VbqaL_eHhKY), where their head of design shows tuning tools she has an agent build for her. None of its examples are reused here.
