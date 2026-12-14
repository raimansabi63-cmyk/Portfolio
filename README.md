# Mansabi Rai - Front-End Developer Portfolio

`index.html` is a complete, self-contained website: the styles, code and photo are all inside it.
Double-click it and it works. No folders or internet tools are needed (fonts and website previews
load from the internet when online).

## Open it
- Double-click `index.html`, or
- In VS Code: open this folder, install **Live Server**, right-click `index.html` > **Open with Live Server**.

## Put it on GitHub and make it live
1. Create a new empty repository on github.com (for example `portfolio`).
2. Upload everything in this folder (keep `index.html` at the top level), or in the VS Code terminal run:
   ```
   git init
   git add .
   git commit -m "Add portfolio website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
   git push -u origin main
   ```
3. On GitHub open **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After about a minute the site is live at `https://YOUR-USERNAME.github.io/portfolio/`.

## Editing
Everything is in `index.html`: the `<style>` block holds colors and fonts (theme variables at the top),
the `<script>` block at the bottom holds the behavior (search for `EMAIL` to change contact details).
To change the photo, replace the long `data:image/jpeg;base64,...` text in the `<img id="pic">` tag.

## Real AI in the chat robot (optional)
See `worker/DEPLOY.md`. Without it the robot still works using built-in answers.
