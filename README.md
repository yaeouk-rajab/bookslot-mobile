# bookslot-mobile

A Flutter customer app for booking appointments and paying deposits
against [`bookslot`](https://github.com/arb-rajab/bookslot)'s real,
production-shaped public booking API — pointed at a seeded demo tenant, not
real business data. This is the public, portfolio-demo half of a
private/public repo pair; see
[`docs/project-memory/00-project-brief.md`](docs/project-memory/00-project-brief.md)
for the full story.

## Screenshots

![Book an appointment screen showing "Could not load services" with a Retry button](docs/screenshots/launch.png)

_A real capture: the app's first screen on an Android emulator, produced by the manual `Screenshots` workflow (`.github/workflows/screenshots.yml`). No backend runs in CI, so the services list cannot load and the screen shows its error state with a Retry button. It is a debug build, hence the corner banner._

## What it does

- Browse a demo studio's services and real, derived availability.
- Book an appointment and pay a deposit via Stripe (**test mode only**).
- View your bookings and their live status on this device.
- Get a local reminder notification ahead of your appointment.

See [`docs/project-memory/01-scope-and-non-goals.md`](docs/project-memory/01-scope-and-non-goals.md)
for what it deliberately does not do (no admin features, no real push, no
live Stripe credentials, no self-service cancellation yet — bookslot has
no customer-facing cancel endpoint).

## Running it

```sh
flutter pub get
flutter run \
  --dart-define=BOOKSLOT_API_BASE_URL=https://your-bookslot-instance/api \
  --dart-define=BOOKSLOT_TENANT_SLUG=demo-studio \
  --dart-define=BOOKSLOT_STRIPE_PUBLISHABLE_KEY=pk_test_...
```

All three `--dart-define` values default to the public demo configuration
(see `lib/config/env.dart`) if omitted.

## Testing

```sh
dart format --output=none --set-exit-if-changed lib test integration_test
flutter analyze
flutter test --coverage
```

`integration_test/booking_flow_test.dart` needs a booted emulator/simulator
or connected device (`flutter test integration_test`) — it is not run in
CI. See [`docs/project-memory/03-testing-strategy.md`](docs/project-memory/03-testing-strategy.md).

## Documentation

Full project memory — architecture, scope, decisions, testing strategy,
backlog, session handoffs — lives in
[`docs/project-memory/`](docs/project-memory/).

## License

MIT — see [`LICENSE`](LICENSE).

## Releasing

Releases are signed by `.github/workflows/release.yml`. It needs a PKCS12
keystore with the alias `release`, stored in two repository secrets. Create it
once, outside the repository:

```bash
keytool -genkeypair -keystore release.p12 -storetype PKCS12 -alias release \
  -keyalg RSA -keysize 4096 -validity 10000 -dname "CN=Your Name"
base64 -w0 release.p12 | gh secret set ANDROID_KEYSTORE_BASE64
gh secret set ANDROID_KEYSTORE_PASSWORD
```

Keep a backup of the keystore and its password: without them, installed copies
of the app cannot be updated.

Run the workflow by hand from the Actions tab to build, sign and test without
publishing. To release, push a tag `vX.Y.Z` (or `vX.Y.Z-rc.N`) on a commit of
`main` after CI has passed there. The version name and code come from the tag.
The GitHub Release holds the signed APK and AAB with checksums and build
provenance:

```bash
gh attestation verify <file>.apk --repo <owner>/<repository>
```

The app is built against the demo defaults in `lib/config/env.dart`. To point a
release at your own server, set the repository variables
`BOOKSLOT_API_BASE_URL`, `BOOKSLOT_TENANT_SLUG` and
`BOOKSLOT_STRIPE_PUBLISHABLE_KEY` (a test-mode `pk_test_` key).
