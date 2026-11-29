# Studio — 3D tours website

Single-page marketing site for a Sri Lankan studio that makes 3D virtual tours, websites, digital marketing, content, videography and graphic design for hotels, villas, restaurants and apartments. The business name is not decided yet: "Studio" is a placeholder.

## Files
- `index.html`: the whole site (HTML, CSS and JS in one file, no build step). Open it through a local server, not file://, so the frames load: `npx serve .` or `python -m http.server`.
- `frames/f000.webp` … `frames/f149.webp`: 1280×720 frame sequence for the hero. The page scrubs through them on scroll and draws them to a canvas.

## Page structure (landing-page formula: hero, proof, problem, solution, how it works, FAQ, final CTA)
1. Hero: sticky canvas frame sequence (420vh tall section), headline "Step inside", caption cards that swing in, tour hotspots on the last frame, mini floor plan and room progress.
2. Social proof: hidden until real data is added to `PROOF` in the script. Never invent clients or quotes.
3. Problem, 4. Solution (6 services with line drawings), 5. How it works (3 steps on a CSS 3D layer stack), 6. FAQ, 7. Final CTA form plus footer.

## Design rules
- Colours: page #F4F6FB, ink #0F172A, one accent #2563EB; hero background #DAE5E7 to match the frames.
- Type: League Gothic (giant display), Instrument Serif (section headlines, upright, no italics), Outfit (everything else, weights 400/500).
- Spacing on a 4px grid. Buttons 10px radius, cards 16px. No gradients on surfaces, no glows, no emoji, no looping animations.
- Signature detail: the blue hotspot ring, used for markers only.

## Still to do
- Real business name, email and phone (placeholders now).
- The contact form only shows a confirmation; connect it to email or WhatsApp.
- Add real social proof to `PROOF`.
