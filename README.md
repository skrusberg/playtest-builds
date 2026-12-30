# Playtest builds

Encrypted game builds for the [Playtest Area](https://skrusberg.github.io/playtest.html). The files cannot be used without the password for each game.

Never commit an unencrypted build or a password here: this repository is public.

## Updating a game

Clone this repository next to `skrusberg.github.io`, then run this in `skrusberg.github.io`:

```
node tools/encrypt-playtest.mjs <game> <web export folder> [Windows build .zip]
```

It replaces the game's folder here. Then publish it as the only commit, so old builds do not pile up in the history:

```
git checkout --orphan fresh
git add -A
git commit -m "Update <game>"
git branch -M main
git push --force origin main
```
