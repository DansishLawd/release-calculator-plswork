# Rollout Calendar v2-fix3 (Classic + Chrome fixes)

**What’s fixed**
- Freeze on **New Project**: we no longer pass an `id` on insert (DB autogenerates it).
- **Cancel** on both modals doesn’t validate and just closes.
- **New Task** works even if you leave fields blank (defaults to *Untitled task* and today’s date).
- Friendly guard if you try to add a task without an active project.

**How to run on Chrome**
- Best: run a tiny local server so Chrome’s storage works 100%:
  - macOS/Linux: `python3 -m http.server` then open http://localhost:8000
- Or deploy static to Vercel (no build step).

**Deploy**
Unzip → open `index.html` (or push to GitHub → import on Vercel).
