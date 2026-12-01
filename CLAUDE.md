# Studio — 3D tours website

Single-page marketing site for a Sri Lankan studio that makes 3D virtual tours, websites, digital marketing, content, videography and graphic design for hotels, villas, restaurants and apartments. The business name is not decided yet: "Studio" is a placeholder.

## Files
- `index.html`: the whole site (HTML, CSS and JS in one file, no build step). Open it through a local server, not file://, so the frames load: `npx serve .` or `python -m http.server`.
- `frames/f000.webp` … `frames/f149.webp`: 1280×720 frame sequence for the hero. The page scrubs through them on scroll and draws them to a canvas.
- `images/*.webp`: the six service card images (tour 1600px wide, the rest 1200px).

## Page structure (landing-page formula: hero, proof, problem, solution, how it works, FAQ, final CTA)
1. Hero: sticky canvas frame sequence (480vh tall section), headline "Step inside", caption cards that swing in, tour hotspots on the last frame, mini floor plan and room progress. The last 60vh is an exit: cards leave first, then the whole stage fades to the page background while the next section (pulled up by `margin-bottom:-50vh`) rises over it, so there is no hard edge.
2. Social proof: hidden until real data is added to `PROOF` in the script. Never invent clients or quotes.
3. Problem, 4. Solution (6 services with images), 4b. Demo `#demo`: three example 3D scenes from SuperSplat (superspl.at) in `SCENES`, by other creators. Show a poster first and load the viewer iframe only on click. Always keep the SuperSplat credit and each creator's name and licence; these are not Studio's work. 5. How it works (3 steps on a CSS 3D layer stack), 6. FAQ, 7. Final CTA form plus footer.

## Design rules
- Colours: page #F4F6FB, ink #0F172A, one accent #2563EB; hero background #DAE5E7 to match the frames.
- Type: League Gothic (giant display), Instrument Serif (section headlines, upright, no italics), Outfit (everything else, weights 400/500).
- Spacing on a 4px grid. Buttons 10px radius, cards 16px. No gradients on surfaces, no glows, no emoji. The only looping motion is the two marquees and the background dot grain.
- Signature detail: the blue hotspot ring, used for markers only.

## Effects layer (second script, `type="module"`)
- Libraries from jsDelivr: three.js 0.160.0 (import map) and GSAP 3.13.0 with ScrollTrigger and SplitText. No ScrollSmoother: it breaks the `position:sticky` scenes in the hero and "How it works".
- Loader ("STUDIO 0%") and hero intro, a difference-blend cursor dot (desktop), letter reveals on `h2.sec`, `.cost .w` and the footer word, and marquees (`.strip`) in Services and Contact.
- A fixed WebGL canvas `#fx` sits behind the page: a dot cloud drawn from three simple icons in `ICONS` (Problem: house with a question mark, FAQ: chat bubble, Contact: calendar with a check) that forms on the three `.spot` boxes (Problem, FAQ, Contact) and bursts between them, plus dust and a dot grain. The hero, cards and footer are opaque and cover it; `.white` bands are translucent so it shows through.
- `prefers-reduced-motion`: no loader, intro, reveals or marquee loops; the cloud still follows the scroll.

## Still to do
- Real business name, email and phone (placeholders now).
- The contact form only shows a confirmation; connect it to email or WhatsApp.
- Add real social proof to `PROOF`.
