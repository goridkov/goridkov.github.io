---
title: "Designing Friction into AI with a Variable-Resistance Keyboard"
image: "/assets/images/typing.gif"
---

Generative AI is designed to be fast and frictionless, but the energy each prompt uses is invisible to the user. We studied whether adding physical friction to the interaction could make people use AI more deliberately.

**Physical Prototype:** We built a variable-resistance keyboard that uses a custom inflatable TPU bladder sitting between the keycaps and base plate of a keyboard. The bladder is filled with air to increase typing resistance, and this resistance is controlled by an Arduino and motor to control how much resistance the user feels.

<figure>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px;">
    <img src="/assets/images/rr-state1.jpg" alt="Keyboard with the bladder deflated (no resistance)" style="border-radius: 8px;">
    <img src="/assets/images/rr-state2.jpg" alt="Keyboard with the bladder inflated (maximum resistance)" style="border-radius: 8px;">
  </div>
  <figcaption>The bladder deflated (no resistance) and inflated (maximum resistance), shown with keycaps removed.</figcaption>
</figure>

We also built an eco-feedback browser extension displaying various energy metrics about the user's AI usage in their current session. We tested both prototypes in a user study with 30 participants, who used ChatGPT to storyboard a new product, once with the digital feedback alone and once with the keyboard added. We combined think-aloud sessions, eye tracking, workload surveys, and interviews to understand how each modality shaped their behavior.

<figure>
  <img src="/assets/images/rr-setup.jpg" alt="Full study setup with keyboard, air supply, and laptop running ChatGPT" style="border-radius: 8px;">
  <figcaption>The full study setup: keyboard, air supply, and ChatGPT with the extension.</figcaption>
</figure>

The keyboard made people slow down: participants used fewer tokens, refined their prompts, and began weighing output quality against environmental cost. Different people responded to different cues, some to the physical resistance and others to the numbers, and combining the two reached the most users. The study also showed how easily abstract metrics are ignored, an important lesson for designing feedback that people actually notice.

*Published in the Proceedings of ASME IDETC 2026, with Allison Yuh, Diana Bolanos, and Kosa Goucher-Lambert.*

<a href="/assets/pdfs/goridkov-rr-idetc.pdf" class="btn btn--primary">Read the paper</a>
