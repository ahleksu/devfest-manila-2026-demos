# DevFest Manila 2026 demos

Live demo apps for the talk "Planner, Executor, Auditor: Choosing Gemini 4 Models Like a Team Lead".

- `photobooth-single/`: the single-model run. Gemini 4 Neon wrote the whole app.
- `photobooth-split/`: the role-split run. Gemini 4 Neon wrote the plan, and Gemini 4 Hydrogen built the app.
- `redesign-single/`: the single-model website redesign. Gemini 4 Neon built the page.
- `redesign-split/`: the role-split website redesign. Gemini 4 Neon wrote the plan, and Gemini 4 Hydrogen built the page.

Both runs used the same task prompt in Google AI Studio on 2026-11-28. Each app is one `index.html`. The single-model app is published as Neon wrote it. After the run, we added the DevFest Manila backgrounds, the DevFest Manila badge, and the GDG lockup to the role-split app, with the organizers' approval. The apps use the camera in your browser only. They upload nothing and load nothing from other hosts.

The site is served with GitHub Pages from the `main` branch.

The two redesign pages are an unofficial redesign exercise of a saved Car-Part.com homepage. They are not affiliated with Car-Part.com. Each page shows that disclaimer at the top, tells search engines not to index it, and blocks the search form before any page script runs, so it sends nothing and saves nothing. The six hidden form tokens that the saved page captured from the live site are replaced with `DEMO`. Apart from those four changes, the pages are published as the models built them. `publish.py` in the talk repository makes the copies.
