# Christmas Word Adventure

A Christmas English vocabulary adventure created by Apostolos Kritsiniotis in Lovable (Learn Joy Speaks), independently hosted on GitHub Pages.

## Play
Learn Words, Quiz Time, Memory Match, Spelling Bee, Word Scramble, and Match the Pictures (ten pictures and ten shuffled words, suggested by pupils). The same 20 illustrated vocabulary items and original game logic are retained. The app uses 100 pre-generated recordings in five Microsoft Edge neural voices (British, American and Australian English), randomly varied on repeated plays and a locally bundled Nunito font. No account, paid API, database or Lovable runtime is required. Progress stays in the browser's local storage.

## Build and maintain
`source.zip` contains the adapted React + Vite + TypeScript source, package lock, original images, generated MP3s and build configuration. Extract, then `npm ci` and `npm run build`. Deploy the contents of `dist/` to a static host. The original private repository was not changed. The built files in the root of this repository are deployed by GitHub Pages.
