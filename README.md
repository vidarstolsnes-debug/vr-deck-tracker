# VR deck tracker

Deck tracker for Pokémon TCG, laget for nettleseren i Meta Quest 3 mens man spiller med fysiske kort.

- Lim inn decklista (PTCG Live-format), marker kort som trukket, discard eller premie, og se sjansen for å trekke nøkkelkort.
- **Skann** (prototype): bruker headsetets kamera til å kjenne igjen kortet du holder i rammen. Lær kortene først med «Lær kortene». Alt lagres bare i nettleseren på enheten.

Åpne siden via GitHub Pages og gi den tillatelsen «Headset cameras» (lås-ikonet ved adressefeltet).

## AR-overlay

Trykk **AR** (vises bare i nettlesere som støtter WebXR, som Quest-nettleseren). Panelet svever ved siden av deg over passthrough-bildet. Pek og klyp (eller trykk avtrekkeren) for å trykke på knappene. «Flytt panelet hit» legger det foran der du ser.

## Tredjepartsfiler

- `lib/tf.min.js`: TensorFlow.js 4.22.0, Apache 2.0
- `model/`: MobileNet v1 0.25 224 fra tfjs-models, Apache 2.0
- `lib/three.module.min.js`: three.js r170, MIT
