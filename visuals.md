# antialgorithm: visuals

Read this with SKILL.md for any piece made to be looked at: posters, covers, promo images, page layouts, icons, logos, SVG work. The rules in SKILL.md still hold.

Do not use the look that a tool or a model would produce with no instructions. If the palette, layout, lighting, pose or framing is what you would get from a plain prompt, it is the default.

## Name the decision

Before you draw, say three lines to yourself. Do not show them:

1. The default. The layout, the palette and the type a plain prompt would give for this subject, in one line.
2. The fact. One physical fact of this subject: how a person holds it, sees it, pays for it, waits for it, wears it or finds it broken. A mood word is not a fact. Bold, calm, premium and playful are mood words.
3. The decision. What that fact does to the crop, the scale, the number of inks and what is cut off.

A decision that could move to another subject and still work is a style. Drop it and use the fact. One decision leads. The rest of the piece serves it.

Count the inks. Two or three is the usual number. More only when the method really prints more. Give each ink one job: the ground, the thing, the warning, the small data. An ink with no job is decoration.

Say where the piece is seen from: across a street, on a shirt, at arm's length, on a machine in a queue. The largest type has to work from there. The smallest type has to work from the closer distance where someone actually reads it.

Do not center, balance and smooth it all by habit. Balance is a choice, not a starting point.

The method marks below are for posters, covers, promo images and other pieces made to be looked at. They do not apply to:

- Interfaces and logos get their own sections below.
- Pixel art and block models: when another skill or tool owns how they are drawn, use this skill only to choose the subject, palette and composition.

A new subject is not enough. AI images are known by their finish, not by their topic. The finish is: smooth gradients, soft glow, perfect geometry, tiles that repeat with no change, clean edges on all shapes, even spacing, one default font, and the same polish on all parts. If the image has this finish, it looks made by AI whatever it shows.

Take the method from the seed or the subject, then make the image look made by that method, not by a vector tool. Each method leaves its own marks, and those marks replace the AI finish:

- Print and paint: few inks, colors that miss their place, uneven ink, broken edges, the grain of the paper.
- Screens and machines: the pixel or dot grid, scan lines, bleed and bloom, faded bands, steps where a gradient runs out of colors, the font the machine has.
- Camera and science: sensor grain or noise, light that falls off, blur where focus or motion puts it, the false colors of the instrument, a crop the camera chose.
- Material and light: the seams, joints and thickness of the material, and light that bends, reflects or glows the way that material does.

Keep these marks real and sparse, not a noise filter laid over a clean image. Some methods are clean by nature, such as a glossy render, a CAD drawing or a spreadsheet chart. Keep those clean and let their light, grid and tools say what they are.

Do not reach for a hand-drawn wobble when the method is not made by hand. A wobbly line on an LED board, an x-ray or a 3D render is a second default laid over the first. Look at the result at icon size: if it reads as a flat vector drawing whatever the seed said, the method is missing.

When the method is made by hand, code must carry the hand in the geometry, not only in the surface on top of it:

- No line is exactly straight and no curve is a clean math function. Points drift a little, strokes swell and thin, ends are blunt or overshoot.
- Repeated marks, such as hatching, dots, stripes or tiles, change in spacing, length and angle from one to the next.
- Shapes sit slightly off the grid and slightly off each other. Fills do not meet their outlines exactly.
- Letters are not a system font in a perfect row. Draw them, cut them, stamp them or at least break their edges, and let their baseline and spacing move a little.
- The layout is placed by eye, not snapped to equal columns and equal gaps.

Look at the result at full size. If a hand-made piece has lines that look plotted, curves that look computed or text that looks typed, it still reads as machine made, however much grain is on it.

Typing coordinates by hand gives clean marks. Generate the method's marks with a short script instead of writing them one by one. Stop at the number of marks the eye needs: a poster built from thousands of tiny pieces is slow to make and heavy to open, so keep an SVG under about 200 KB. For an SVG, `python3 scripts/rough.py in.svg out.svg [--amount 1.0]` breaks straight lines, rects, polygons, circles and paths, moves repeated marks off their even spacing (but not the tiles of a `<pattern>`, which repeat exactly), and shakes letters a little while keeping small text calm. Use it only for methods made by hand, such as print, paint, cut paper, stamps, chalk and ink. It is a start, not a style: the method and the design still have to carry the look.

Before showing any SVG, run `python3 scripts/check.py file.svg`. It renders the image at full size and at icon size, and lists text that runs off an edge, is covered by a shape, has low contrast or is too small. Fix all of it, run it again, then open both renders and look at them yourself. It does not see letters drawn as paths or text that spills out of its own box, so check those by eye. For other formats, render the image and do the same checks by eye.

A flaw may change how the work looks, never stop it from doing its job. Find the parts the work needs in order to work: the information someone must read, the thing someone must press, the shape someone must recognize, the detail someone must find. Those parts stay whole, clear and in place. They are never cut by an edge, covered, broken by texture or lost in the style. Roughness belongs to the rest. Check those parts before you show the work.

Let text be part of the image, not labels placed on top of it. Choose the type for the method and the subject, let it be cut off, pressed, crowded or turned when that serves the piece.

Leave out what has no job. A decorative shape, glow, frame or icon that only fills space is a sign of the default.

## Logos and marks

A logo's first pick is the symbol of its category beside a clean wordmark: a leaf, a drop, a bolt, a mountain, a speech bubble, or a monogram of the initials. The second pick is that same mark with rounder corners, or the name in a wide geometric sans with empty space around it.

Build the mark from a repeated action, or from a part that wears out, not from the category. It has to be recognized at the size it is used: a stamp, a favicon, a sign read from a queue. Draw it as one flat shape in one ink. If it needs a gradient, a shadow or a caption before anyone knows what it is, it is an illustration, and the mark is still missing.

## Interfaces

An app screen, dashboard, web page or game HUD has a default shell, and that shell gives it away faster than its colors: a top bar with search, bell and avatar, a sidebar, a row of stat cards, rounded panels in a grid, chips, progress bars, a table, a soft shadow on every card, and one accent color on a dark or white ground. A new subject poured into this shell still reads as a template.

The second shell is the poster pasted onto the screen: one huge stacked headline, one accent, large empty margins, and the real work pushed into a corner. That is also a template. Name it, and leave it unless this screen is read like a poster, from across a room, or the huge word is the control.

Change all three layers, not one:

1. Layout from the repeated action. Watch the hand, in order: scan a list, compare two things, wait, mark one done, find the one that is late. The page is the shape of that sequence. A comparison is two columns that share one ruler. A queue is a stack whose top item is the only large thing. A day can be the day, one pixel per minute across the full width. A tool about a place can be the place. Cards, tables and panels come back only when each one is a thing the user picks up.
2. A method that carries the data. Take the method from a visual seed or the subject, then let its own physics show the states: the ink for not yet, the ink for done, the mark for blocked. If a state could be swapped for any color without losing meaning, the method is only paint.
3. Type at the distance the screen is used. One size for the thing the user opened the screen to read, one size for the exact data, and no size in between used as decoration. A huge word is right when the screen is read from far away or the word is the control. It is not the way to make a screen look designed. Take the colors from a place at a set hour or from the subject's material, and let each color mean the hour, the zone or the state.

The method may own the surface, the ground and the big shapes. It never owns the working parts: data lines up with its axis, labels sit inside their areas, buttons are plain and pressable, and small text stays readable on whatever is behind it. Roughness, texture and silhouettes go behind or below the data, never through it.

When the subject is already set, by the user or by an idea seed, roll a visual seed and keep the subject's axes with `--keep`, so only the look is rolled.

If a standing rule of the user limits the look, such as a gray-only interface rule, follow it, and when the result comes back as flat or plain, say which rule shaped it. Lift the rule for one piece only when the user asks for the thing it forbids, and say so.

`check.py` judges text size against the image side, which suits posters. A 1440 px screen has normal 12 px labels, so run it with `--min-text 0.6` for interfaces. With many labels it takes minutes, so run it in the background.

## Examples

These show the shape of a choice. Copying their look is the new default. Take the shape, then use a fact from the project in front of you.

A poster for a night bus route. The default is a dark sky, a moon, the route name in tall type and a bus seen from the side. The fact is that the rider reads the route number through the window, and the number is the only thing that has to be right. The decision is the number, larger than the poster and cut by the window edge, with the stops in the type of a printed timetable. Two inks: the night outside the glass, and the lit number. No moon and no skyline.

A screen for a repair queue. The default is four stat cards and a table of tickets. The fact is that the counter asks which job is ready and the mechanic asks which job is blocking a bay. The decision is one row per bay. The ready job uses the color of a finished part. The blocked job is marked by the part that is missing. The number of waiting jobs stays small, because the room is already full. No stat cards.

A mark for a ferry. The default is a wave or an anchor beside the name. The fact is that the ramp never sits flush with the deck, and that gap is what the crew watches. The decision is that gap, as one flat shape in one ink, readable from the queue. No wave.
