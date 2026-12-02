# 432-prep

Quarto source for the 432 course preparation notes.

## Update the GitHub Pages website

The Quarto document is configured to generate a **single, self-contained** `index.html`. Its CSS, JavaScript, and other local resources are embedded, so you do not need to upload a separate `*_files/` folder.

1. Open `432-inc2-prep.qmd` in RStudio or VS Code.
2. Render it with Quarto (or run this in the repository folder):

   ```bash
   quarto render 432-inc2-prep.qmd
   ```

3. Quarto writes the output as `index.html` automatically. Do not rename it.
4. Commit and push **both** the updated `432-inc2-prep.qmd` and generated `index.html` to the `main` branch.

GitHub Pages serves `index.html` from the repository root. Because the HTML is self-contained, the generated `432-inc2-prep_files/` folder is not needed for this setup.

If rendering fails, resolve the R package or code-chunk error shown by Quarto before publishing; do not upload an older HTML file.
