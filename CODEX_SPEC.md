# ASCII Art Animal & Object Generator

## Goal
Create a single self-contained HTML file (`index.html`) that generates random ASCII art animals and objects using Unicode block characters and keyboard characters. The user clicks a "Generate" button to get a random creature/object, and a "Copy" button copies it to clipboard formatted correctly for pasting into WhatsApp/Messenger.

## File Manifest
- `/home/raymo/ascii-art-generator/index.html` — single HTML file, all CSS and JS inline

## What to Build

### Art Collection (minimum 30 presets)
Include BOTH animals AND objects. Animals should include at least: cat, dog, bird/falcon, owl, fish, snake, rabbit, crab, turtle, penguin, stag/deer, bat, hedgehog, snail, butterfly, elephant, whale, wolf, fox, monkey. Objects should include at least: house, car, rocket, sailboat, tree, castle, lamp, bicycle, cup/teacup, sword, crown, robot, piano, umbrella, Christmas tree, moon, sun, mountain, guitar, tent.

Each art piece is an array of strings (the lines). Use combinations of these characters creatively: `█ ▓ ▒ ░ ▄ ▀ ▌ ▐ ▌ ▐ ▔ ▕` (block chars), `╱ ╲ ╳ ╵ ╶ ╷ ╸ ╹ ╺ ╻ ◉ ◎ ◌ ○ ●` (box drawing & circles), `▁ ▂ ▃ ▄ ▅ ▆ ▇ █ ▉ ▊ ▋ ▌ ▍ ▎ ▏ ▐ ░ ▒ ▓ ▔ ▕` (shade blocks), `▲ △ ▴ ▵ ▶ ▷ ▸ ▹ ► ▻ ▼ ▽ ▾ ▿ ◀ ◁ ◂ ◃ ◄ ◅ ◆ ◇ ◈ ◉ ◊ ○ ◌ ◍ ◎ ● ◐ ◑ ◒ ◓ ◔ ◕ ◖ ◗` (geometric shapes), standard ASCII `( ) [ ] { } < > / \ | - _ = + : ; ' " , . ! ? @ # $ % ^ & * ~ \``

### UI Features
1. **Dark theme** — dark background (#1a1a2e or similar), light text, accent colors
2. **Large display area** — monospace font (Courier New, monospace) centered on page
3. **"Generate" button** — picks a random art piece from the collection and displays it
4. **"Copy" button** — copies the art text to clipboard. On success, shows a brief "✓ Copied!" tooltip
5. **Category filter** — optional: buttons to filter by "All", "Animals", "Objects" so user can pick what type to generate
6. **Count badge** — shows "Art #3 of 40" so user knows how many total pieces exist
7. **Smooth transition** — gentle fade when switching between pieces

### Formatting Rules
- Each art piece must be an array of strings that renders correctly in monospace
- Lines should be trimmed of trailing whitespace (no ragged right edges)
- Art must render well at standard font size — not too sparse, not cramped
- The entire art must fit within ~50 characters wide max (good for phone messaging)
- Height should be reasonable (6-20 lines)
- The art MUST be interesting and detailed — not just a few lines. Use shading/block characters to give depth.

### Copy to Clipboard
- Use `navigator.clipboard.writeText()` 
- Copy the FULL art text (join lines with \n)
- After copy, briefly show a "✓ Copied!" toast/indicator
- The art must paste with correct monospace formatting in WhatsApp, Telegram, Messenger etc.

### Design
- Centered layout, max-width ~700px
- Art display area: dark card with subtle border, padding, larger than needed
- Buttons below the art: Generate (primary/accent color) and Copy (secondary)
- Footer: small "raybot.site.pages.dev" text
- Responsive — works on mobile (320px+) and desktop

### Technical Requirements
- NO external dependencies — no CDN links, no frameworks
- Single HTML file
- All art data defined inline as a JavaScript array
- Works offline once loaded
- Accessible button labels
- Smooth CSS transitions

## Verification
1. Open index.html in a browser
2. Click Generate — should show a different art piece each time
3. Click Copy — should say "✓ Copied!"
4. Paste into a text editor — should preserve monospace formatting
5. Test on phone-width viewport
