# Prompt Rules

## Finished Cover Prompt Contract

Every direct image-generation prompt should include:

- Use case: editorial social cover.
- Asset type: `3:4 vertical Xiaohongshu cover, 1080x1440 style`.
- Exact masthead: `Everlight AI`.
- Exact slogan: `FOR A SLOWER WISER YOU.`
- Issue number and year.
- Exact Chinese main headline.
- Exact English title.
- Exact bilingual description.
- Exact side categories.
- Upper-zone layout rules.
- Lower-zone smooth digital illustration scene.
- Style constraints.
- Forbidden items.

## Prompt Template

```text
Use case: infographic-diagram / editorial social cover
Asset type: 3:4 vertical Xiaohongshu cover, 1080x1440 style

Primary request:
Create a complete restrained editorial cover in an original "Everlight AI" slow journal style. Do not copy or use the brand name THE OBSERVER. Use the exact masthead: "Everlight AI". Smooth warm off-white background, high-contrast black serif-style typography, thin blue-gray rules. The visual finish must be clean and polished, not pencil-like or faded.

Exact readable text to include:
- Masthead: "Everlight AI"
- Slogan: "FOR A SLOWER WISER YOU."
- Issue number: "<issue>"
- Year: "Year <year>"
- English title: "<english_title>"
- Main Chinese headline, very large, two lines: "<line_1>\n<line_2>"
- Description: "<english_description>\n<chinese_description>"
- Side category labels: "成长&自我", "心理&认知", "社会观察", "拾光阅览室"

Composition:
Upper 60% is newspaper-like editorial typography area. Left aligned masthead "Everlight AI" at top in large elegant serif-style letters, issue number and year at upper right, thin horizontal divider. Oversized Chinese headline dominates the upper-middle. Description sits below headline. Side column has a thin vertical blue-gray divider and four compact Chinese category labels. Use small blue-gray horizontal ticks between category labels.

Bottom 40% is a smooth digital editorial illustration: <scene>. Use clean flat color, crisp edges, controlled soft shadows, and polished surfaces. The emotion is <emotion>, not <wrong_emotion>.

Style:
Restrained, premium, editorial, quiet, long-term brand feeling. Smooth cream, black, blue-gray, and a limited accent palette from the scene. Simple human-centered illustration, clean flat digital finish, no visible paper texture.

Constraints:
Chinese and English text must be crisp and correctly written. No pencil texture, no sketch shading, no watercolor wash, no faded ink, no aged paper grain, no visible paper fibers, no wall-note text, no watermark, no QR code, no fake logos, no creator handle, no cheap glowing gradient, no cyber style, no over-cute cartoon.
```

## Illustration Scene Rules

The scene must translate the abstract insight into a visible moment:

- Waiting or expectation: window, phone face down, unopened message, clean morning light.
- Comfort zone: doorway, small room, larger street outside, quiet uncertainty.
- Self-rescue: early bus stop, empty street, small bag, pale sky.
- Social observation: public place, queue, office, supermarket, subway, apartment corridor.
- Reading room: clean desk, book stacks, lamplight, annotations, calm archive feeling.

## Negative Prompt Ideas

Use these as constraints when needed:

```text
No despair poster feeling, no crying close-up, no motivational poster pose, no neon tech glow, no fake newspaper logo, no copied masthead, no watermarks, no QR codes, no random tiny text, no garbled Chinese, no cluttered decorative stickers, no pencil texture, no watercolor wash, no faded paper grain, no vintage notebook look.
```
