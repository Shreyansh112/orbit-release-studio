# Orbit · Film and music release studio

[Open the live demo](https://orbit-studio-releases.greyfruit32.chatgpt.site)

Orbit helps a producer answer two questions at the start of the day. What launches next? Which tasks need attention?

## Try it in under a minute

1. Open **Solar Drift** and check off the trailer cut. Watch the completion bar and open task count change together.
2. Pick a day in **Calendar**, create a release and check its date in **Releases**.
3. Move a card in **Tasks** by dragging it or changing its status in the editor.
4. Use **Idea lab** to draft a campaign post and turn it into a task with the copy attached.

## Run locally

Extract `Orbit-source.zip` and open the `Orbit` folder. Use Node.js 24 and npm.

```sh
npm ci
npm test
npm run dev
```

Open http://localhost:3000. Run `npm run build` to create the static site in `out/`.

## Implementation

Next.js, React, strict TypeScript and Tailwind CSS. The calendar and board share release and task records. A selected-day agenda keeps titles readable on phones.

The sample projects are fictional. Edits stay in your browser. Idea lab uses an on-device model when available and labels its template fallback.

Built with assistance from OpenAI Codex. Original covers were generated with OpenAI image generation.
