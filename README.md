# LabLens AI

LabLens AI is a responsive laboratory learning workspace for engineering students. This build includes a working browser demo of the student dashboard, experiment library, guided workbench, observation tables, calculators, AI helper, apparatus analyzer, reports, instructor studio, admin console, authentication flow, saved experiments, activity history, mobile navigation, and dark mode.

## Open the demo

Open `index.html` in a browser. The demo stores progress, saved experiments, observations, profile changes, custom instructor experiments, demo users, and theme preference in browser local storage.

## Demo behavior

- AI replies are clearly marked as demo-mode guidance.
- Apparatus image analysis is a local demo flow and does not upload the image to a server.
- Reports download as text files for a portable no-backend demo.
- Authentication is simulated locally. Connect the auth form to Supabase Auth before using real student accounts.

## Production integration checklist

1. Add Supabase Auth and replace the local demo account.
2. Move experiment content into database tables with instructor/admin row-level security.
3. Add Supabase Storage for manuals, student images, and report files.
4. Add a server-side AI function and keep provider keys out of the browser.
5. Replace demo image analysis with a multimodal model response and show confidence plus safety constraints.
6. Generate PDF reports on the server or with a trusted client-side PDF library.

The visual language is intentionally kept close to the LabLens dashboard prototype: navy text, teal actions, purple AI surfaces, soft cards, and responsive layouts.





## Shareable MVP

GitHub Pages deployment: https://tejas190p.github.io/tejas-starts/
