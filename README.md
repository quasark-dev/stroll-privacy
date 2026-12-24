# Stroll: privacy policy and account deletion

Two public web pages for **Stroll**, a mobile app operated by Quasark:

- [Privacy policy](https://quasark-dev.github.io/stroll-privacy/) (`index.html`)
- [Delete your account](https://quasark-dev.github.io/stroll-privacy/delete-account/) (`delete-account/index.html`)

GitHub Pages puts every push to `main` online by itself.

## Changing them

- **The policy has to be true.** When the app stores something new, sends data to another company or keeps it for another
  time, change the policy too, with the date at the top. Tell people about important changes before they apply.
- **No files from other companies** (fonts, scripts, pictures): their servers would learn who opens these pages. Nunito and
  Supabase JS are copies in `assets/`. To update Supabase JS, take `dist/umd/supabase.js` out of its npm package.
- The colors come from `DESIGN.md` in the app's repository.

Questions: strollaroundworld@gmail.com
