# Sloshie store page (CurseForge and Wago)

**Name:** Sloshie
**Summary (one line):** Liquid health, power and cast bars that slosh, splash, boil at low health and glow when you're healed.
**Categories:** Unit Frames, Combat (CurseForge tags: Unit Frames, Buffs & Debuffs if offered)
**Game version:** WoW Forever
**Licence:** All Rights Reserved
**Logo:** logo.png
**Gallery, in this order:** 01 to 11 in addon-media sloshie/ (also in store/gallery/ here)

---

## Description (paste as Markdown)

**Sloshie** fills your health, mana and cast bars with a living liquid. It flows to its new level when you're hit, throws a splash out of its end, turns red and boils when you're in trouble, and shows a heal coming in before it lands. It works with **Forever Unit Frames** and with Blizzard's own frames.

![Sloshie in a fight](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/01-liquid-bars-in-action.gif)

### Why Sloshie

Sloshie started with **Smooth Experience Bar**, a lovely addon that made an experience bar feel alive and got me wondering what the rest of my bars could look like. I found a few addons that did parts of what I wanted, but none of them were built to cover a whole suite of bars, from health and power to casts, party and bosses. So we set out to build it ourselves, from the ground up, with all our own code and art. Thank you to everyone whose work showed what was possible.

### Play it on WoW Forever

Sloshie is made for WoW Forever. It needs no setup: install it and your bars turn liquid.

### Water that moves like water

*   The liquid flows to its new level instead of jumping, with veins and swirls running through it.
*   Its end runs ahead along the bottom with a rounded nose, like a wave pouring forward. Upright bars have a level surface, like water in a glass.
*   A hit sends a wave along the end that sloshes back and forth and settles.
*   Every hit throws a splash in the liquid's own colour. Crits and big hits splash harder.

### Low health and the rising tide

![Low health and the rising tide](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/02-low-health-and-rising-tide.gif)

*   From 75% health down, the liquid turns little by little toward a warning red and starts to boil, harder and harder, until it churns angrily at 25%.
*   **Rising tide:** while someone casts a heal on you, the space it will fill shows ahead of the liquid as a faint tint with a glowing waterline and rising bubbles.
*   Heals glow gold, heals over time sparkle, and a miss leaves a ripple.

### Holy shields

![A holy shield](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/03-holy-shield.gif)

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

![Your whole screen](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/05-your-whole-screen.png)

![Cast bars](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/06-target-casts.gif)

![Your cast bar](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/07-your-cast-bar.gif)

![Party frames](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/08-party-frames.gif)

![Forever Unit Frames](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/09-forever-unit-frames-in-action.gif)

![Forever Unit Frames at low health](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/10-forever-unit-frames-low-health.gif)

*   Works on Forever Unit Frames and Blizzard's own frames: you, your target, focus, pet, party and boss frames, and your cast bars.
*   Bars that fill sideways or upright, and the druid's small mana bar in cat and bear form.
*   Sloshie only draws over the bars. It doesn't change how your frames work, and turning it off brings them straight back.

### Settings

![Settings](https://raw.githubusercontent.com/Fett-Ohart/addon-media/main/sloshie/11-settings.png)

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
