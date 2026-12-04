# Project context and handoff

Read this together with `AGENTS.md` (repo root). This file explains why the app exists, what was decided so far, and what comes next. `AGENTS.md` has the hard rules.

## Who and why

- Owner: Mary Criativa, a small Brazilian studio that sells digital invitations (birthdays, debutantes, weddings, baby showers). The owner speaks Portuguese (Brazil), so all app text is in Portuguese.
- Today the owner uses a paid third-party invitation builder. This app replaces it: first for the owner's own client work, later sold as a subscription to other invitation makers.
- The best-selling product is the **cinematic invitation** (a vertical video with sound, then the invitation with buttons). Treat it as the most important model.
- The app is inspired by the concept of that competitor tool but must look and feel original. Do not copy its layout, names, colors (it uses purple) or texts.

## How the owner works with a client

1. Creates a project in the dashboard and picks a model.
2. Uploads the media made in other tools (video, art, pages), fills the data and adds buttons.
3. Turns on the "Prévia" watermark and sends it for approval. Status: Rascunho > Aguardando aprovação > Aprovado > Entregue.
4. After payment, turns the watermark off, exports the zip, drops the folder on Netlify Drop and sends the link to the client, who shares it on WhatsApp.

## What is built (all working, tested in a headless browser, not yet on real phones)

- **Dashboard**: editable greeting, counters, status filters, project cards (edit, view, export, duplicate, delete), "Minha marca" (name and logo in the invitation footer).
- **Editor** in 5 steps (data and colors, media, options, buttons, sharing) with a live phone preview, zoom, autosave and preview tabs per screen.
- **Models**: cinematografico, interativo (full-screen art with tap areas), livrinho (book with up to 15 image, GIF or video pages, max 6 videos, drag to reorder, page counter under the preview), revelacao (scratch card), quebracabeca (tap-swap puzzle 2x2 to 5x5), presentes (gift list, one per line `name | price | link`). "Mural de recados" is shown as "Em breve".
- **Buttons**: RSVP, location, WhatsApp, gift suggestion, gift list, Pix, dress code, info, manual, gallery, add to calendar (.ics), replay video, see invitation, custom. Each one can show its default content, show an uploaded image, or open an external link. Unlimited buttons (Location 2, WhatsApp 2...).
- **Button positioning**: each button can stay in the invitation list or be placed on a screen (opening, video, art, book, scratch, puzzle, invitation top). In "Posicionar botões" mode they show dashed outlines to drag and a corner handle to resize. Video has "Início do vídeo" / "Final do vídeo" shortcuts. Styles: theme color, light, glass, invisible (only the tap area over a button drawn in the art). Visibility: always, or only at the end (end of video, last page, after scratching, after solving).
- **Options**: opening screen text and image, countdown, tap effect (hearts, sparkles, confetti), password, preview watermark, video "stop on last frame" or "go to invitation", skip button.
- **Invitation language**: pt, en, es.
- **Export**: zip with `index.html` (code inlined), `midia/` folder and `compartilhar.jpg` for the WhatsApp link preview. The og:image becomes absolute when the final address is filled in step 5.
- **Palette**: dark warm background with off-white, rose and champagne, font Jost. Changed on purpose to look different from the competitor.

## Known limits

- Data lives only in the browser of the device where it was created (IndexedDB). No login, no sync between phone and computer.
- Delivering a link needs the export plus Netlify Drop. There is no online link straight from the app.
- Not yet tested on a real iPhone or Android. Video autoplay with sound and the scratch card on iOS Safari are the riskiest parts.

## Next steps (in priority order, confirm with the owner first)

1. Fix whatever the owner finds when testing on a real phone.
2. Visual polish of editor and invitation on phones.
3. Backend (for example Supabase) to enable: login and subscriptions, online invitation links without export, RSVP list inside the app, message wall, voting, "love counter". Only `js/store.js` should need to change for the storage part.
