# Sloshie store page (CurseForge and Wago)

**Name:** Sloshie
**Summary (one line):** Liquid health, power and cast bars that slosh, splash, boil at low health and glow when you're healed.
**Categories:** Unit Frames, Combat (CurseForge tags: Unit Frames, Buffs & Debuffs if offered)
**Game version:** WoW Forever
**Licence:** All Rights Reserved
**Logo:** logo.png
**Gallery, in this order:** 01 to 09 in addon-media sloshie/ (designed cards, like Bar Buddy and Guild Bulletin)

---

## Description (paste as Markdown)

**Sloshie** fills your health, mana and cast bars with a living liquid that has real weight. It sloshes to its new level when you're hit, throws a splash out of its end, turns red and boils when you're in trouble, and shows a heal coming in before it lands. It works with **Forever Unit Frames** and with Blizzard's own frames.

![Liquid bars](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/01-liquid-bars.gif)

### Why Sloshie

I really liked how **Smooth Experience Bar** looked, and I wanted all my bars to look like that. A few addons did bits of it, but nothing did all of them. So I did it myself.

### Play it on WoW Forever

Sloshie is made for WoW Forever. It needs no setup: install it and your bars turn liquid.

### Water that moves like water

*   **It has weight.** When your health drops or rises, the liquid lags as it gets going, sloshes forward as it stops, then rocks back and settles.
*   **A real liquid top.** Big hits send a wave sloshing from one end of the bar to the other, like water in a tank, before it calms into a slow sway.
*   **A smooth, glowing edge,** drawn one pixel at a time, that leans while it moves and rests as a soft rounded bulge. Upright bars have a level surface, like water in a glass.
*   **Alive inside.** Veins rush with the flow and stretch with the edge, the liquid is darker at the back and brighter at the front, and a thin shine catches the light as it moves.
*   **Froth and drops.** Big pours throw froth ahead of the edge, and a hard swing flings drops off it.
*   **Splashes.** Every hit throws a splash in the liquid's own colour. Crits and big hits splash harder.
*   **Each theme has its own thickness:** Glacier, Magma and Crimson are heavy and slow, Starlight is light and lively, and Quicksilver wobbles tight and quick.

### Low health and the rising tide

![Low health and the rising tide](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/02-low-health-and-rising-tide.gif)

*   From 75% health down, the liquid turns little by little toward a warning red and starts to boil, harder and harder, until it churns angrily at 25%.
*   **Rising tide:** while someone casts a heal on you, the space it will fill shows ahead of the liquid as a faint tint with a glowing waterline and rising bubbles.
*   Heals glow gold, heals over time sparkle, and a miss leaves a ripple.

### Holy shields

![Holy shields](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/03-holy-shield.gif)

*   An absorb shield wraps the whole bar in gold holy glass.
*   Each hit makes it flare and crack a little more, until it bursts into shards when it breaks.
*   When it runs out on its own, it flickers like a dying light and dissolves into rising motes.

### Big moments

*   Your bar drains when you die, looks ghostly while you're a ghost and refills when you come back.
*   Your target's bar cracks when it dies. Level ups and combat starting and ending get their own touches.

### Ten looks

![Ten looks](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/04-ten-looks.png)

*   Class colour, Glacier, Quicksilver, Starlight, Nightshade, Rose Elixir, Liquid Sunlight, Magma, Crimson and Fel. You start on Class colour, so the liquid matches your class.
*   Each has its own splash, spill and bubble-over. Power bars take their power's colour: blue mana, red rage, yellow energy.

### Your frames

I built Sloshie from the ground up to work with **[Forever Unit Frames](https://www.curseforge.com/wow/addons/forever-unit-frames)**, so if you use it, its bars turn liquid with no setup. If you don't, Sloshie works just as well on Blizzard's own frames.

![Cast bars too](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/05-cast-bars.gif)

![Your party](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/06-party-frames.gif)

![Forever Unit Frames](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/07-forever-unit-frames.gif)

![Low health on Forever Unit Frames](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/08-forever-unit-frames-low-health.gif)

*   Works on Forever Unit Frames and Blizzard's own frames: you, your target, focus, pet, party and boss frames, and your cast bars.
*   Bars that fill sideways or upright, and the druid's small mana bar in cat and bear form.
*   Sloshie only draws over the bars. It doesn't change how your frames work, and turning it off brings them straight back.

### Settings

![Simple settings](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/09-settings.png)

*   Open with `/sloshie`, or Options > AddOns > Sloshie.
*   Pick a theme, turn bold effects and the red and gold trails on or off, and choose which bars and frames get the liquid.

### Safe & private

*   **Sends nothing:** no messages to other players and nothing to any website.
*   **Sees no numbers:** it never reads anyone's health or mana. The game works out the colours and sizes for it.
*   **Keeps little:** only its settings and a short list of its own errors, on your computer.

### Controls

*   `/sloshie` opens the settings.
*   `/sloshie theme <name>` picks a theme, for example `/sloshie theme glacier`.
*   `/sloshie on` and `/sloshie off` turn the liquid on or off.
*   `/sloshie log` shows how many problems Sloshie noted, and `/sloshie log clear` empties the list.

### Compatibility

*   WoW Forever.
*   Forever Unit Frames (optional) and Blizzard's default frames.
*   If Smooth Animated Bars is on, Sloshie leaves Blizzard's bars to it, so the two never stack.

### FAQ

**Will it slow my game down?**
Every animation is built for 60 frames a second, and parts that are resting (like the heal preview) do no work at all.

**Forever Unit Frames' own incoming heal and shield overlays disappeared.**
Sloshie hides them while its own tide and shield are showing, so two of each don't stack on top of each other. They come back when you turn Sloshie off.

**Something looks wrong.**
Type `/sloshie log` and tell me what it says, along with what you were doing.
