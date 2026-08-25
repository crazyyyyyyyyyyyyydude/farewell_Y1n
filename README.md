# farewell

A one-time farewell page. Deploy to GitHub Pages.

## Deploy steps

1. Go to github.com, create a new repository (e.g. `farewell`)
2. Upload all files in this folder to the repo (drag & drop on the web interface)
3. Go to Settings > Pages
4. Source: Deploy from a branch
5. Branch: `main` / root
6. Save
7. Wait 1-2 minutes, your site will be live at:
   `https://<your-username>.github.io/farewell/`

## Notes

- The page uses localStorage to track "viewed" state
- Adding `?creator=fireworks` to the URL bypasses the one-time limit
- Adding `?reset=fireworks` resets the viewed state
