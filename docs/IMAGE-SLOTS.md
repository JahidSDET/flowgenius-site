# FlowGenius site: images to generate (Google Flow)

Each slot is marked `data-slot="..."` in index.html. The page currently uses drawn placeholders, because stock image sites can't be reached from the build environment.
Style for all: pure white background, glossy white robotic parts with glowing orange joints, soft studio light, clean and minimal, orange (#ff5a00) accents.

| Slot | Where | Size / shape | What it should show |
|---|---|---|---|
| hero-hand | Hero, right side | Portrait 3:4 | DONE: using your image (assets/hero-hand.webp, FlowGenius branding added). Only worth regenerating at higher resolution; the source was 384×512. |
| service-website | Service card 1 | 4:3 (e.g. 1200×900) | Robotic hand touching a floating glass browser window / website layout |
| service-voice | Service card 2 | 4:3 | Robotic hand with an orange glowing sound wave or a sleek phone headset |
| service-chat | Service card 3 | 4:3 | Robotic hand holding glass chat bubbles |
| service-apps | Service card 4 | 4:3 | Robotic hand holding a glass smartphone showing app tiles |

Optional extras: an Open Graph share image (1200×630) with the logo and "Smart today. Automated tomorrow.", and a favicon.
