# 🎬 NotebookLM / Gemini Notebook Prompt Generator

Profesionální generátor promptů pro tvorbu videa, audia a **Cinematic Video Overviews** v panelu **Studio** (NotebookLM, od července 2026 přejmenováno na **Gemini Notebook**).

## ✨ Funkce

- **3 režimy:** **🎥 Video Overview**, **🎙️ Audio Overview** a **🎬 Cinematic Overview**
- **Podpora oficiálních formátů ze Studio UI:**
  - *Audio:* `Deep Dive`, `Brief` (1 mluvčí), `Critique`, `Debate`, `Immersive` + délka `Shorter / Default / Longer` (anglické UI) a odkaz na doplňkový nástroj [gntb-immersive.netlify.app](https://gntb-immersive.netlify.app/)
  - *Video:* `Explainer` (včetně oficiálních předvoleb stylů: Classic, Whiteboard, Watercolor, Retro Print, Heritage, Paper-craft, Kawaii, Anime + vlastní *Custom visual style*) a `Short` (~60 s)
  - *Cinematic Overview:* anglický steering prompt s šablonami, sekvencemi kamery, hudbou a negativními omezeními (pro steering nebo nástroje Veo / Google Flow)
- **13 stylů vyprávění** — od učitelského po provokativní styl
- **17 uměleckých stylů v 5 kategoriích** — emocionální, konceptuální, historicko-didaktické, moderní i kulturní (včetně anglického popisu a `.avoid` instrukcí)
- **ROLE LOCK a osobnosti mluvčích** — jazykový zámek rolí, rodu a identity pro češtinu (včetně automatického zjednodušení pro `Brief`)
- **Tipy a omezení podle dokumentace Googlu** — připomínka pro *Review producer notes*, upozornění na safety filtry a limit jazyků (Cinematic pouze v angličtině)
- **Počítadlo znaků** — živý ukazatel délky promptu (s upozorněním nad 500 znaků pro klasické pole *Customize*)

## 🚀 Použití

1. Vyber režim: **Video**, **Audio** nebo **Cinematic Overview**
2. Vyber formát, jazyk výstupu a vyplň téma (cílovou skupinu, úroveň hloubky)
3. Nastav styl vyprávění a vizuální styl (u Videa) nebo mluvčí a ROLE LOCK (u Audia)
4. Klikni na **„Generovat prompt“**
5. Zkopíruj výstup do příslušných polí v **Gemini Notebook / NotebookLM Studio**
   - U **Videa** vlož první pole do *Custom / Describe a custom visual style* a druhé do *Steering prompt / Customize* (u *Explainer* lze před renderem zapnout *Review producer notes*).

## 📚 Oficiální dokumentace Googlu

- [Generate Audio Overviews in Gemini Notebook](https://support.google.com/gemininotebook/answer/16212820?hl=en)
- [Generate Video Overviews in Gemini Notebook](https://support.google.com/gemininotebook/answer/16454555?hl=en)
- [Change output language in Gemini Notebook](https://support.google.com/gemininotebook/answer/16261963?hl=en)

## 🎨 Technologie

- Vanilla JavaScript (ES6+)
- HTML5 / CSS3 animace
- Responsive dark UI bez nutnosti build kroku

## 📝 Licence

MIT License – volně použitelné pro jakékoliv účely.
