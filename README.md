# socialess-app.github.io

Public files for the Socialess app, served at https://socialess-app.github.io/.

## rules.json

What the app hides: selectors, phrases, and blocked paths. The app downloads https://socialess-app.github.io/rules.json at launch, with `If-None-Match` and `If-Modified-Since`, and checks again when it comes back to the foreground after 15 minutes or more.

The app keeps its cached or bundled copy when this file is unreachable, is not valid JSON, has a `schema` other than `1`, needs a newer app (`minAppVersion`), or has a lower `version` than the copy bundled in the app.

To change it:

1. Edit `rules.json`, raise `version` by one, and set `updatedAt` to today.
2. Commit to `main`. GitHub Pages publishes it within a few minutes.
3. Copy the same file to `rules/rules.json` in the app repository, so the next release bundles it.

To try a change before it goes live, push it to a branch here and build the app with that branch's raw file:

```sh
flutter run --dart-define=SOCIALESS_RULES_URL=https://raw.githubusercontent.com/socialess-app/socialess-app.github.io/<branch>/rules.json
```
