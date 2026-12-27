# TapFit — Claude Code handoff

## Product and repository map

TapFit is a fitness and nutrition app with authenticated dashboards, gym and at-home workouts, machine scanning/Puck rep tracking, run/walk/ride/swim tracking, food/barcode/menu analysis, recipe planning, hydration, habits/reminders, social feeds, avatars, and XP/achievements. AI features depend on external services; source presence does not establish production availability.

- `src/main.tsx`, `src/App.tsx`: web entry, providers, hash-based routes, native deep-link listeners, global reminder schedulers.
- `src/pages/`, `src/components/`, `src/components/ui/`: screens, feature UI, shadcn/Radix primitives.
- `src/hooks/`, `src/contexts/`, `src/services/`, `src/lib/`, `src/utils/`: state, integrations, tracking/storage services, shared helpers. `src/services/` is client code, not a separate server.
- `src/integrations/supabase/`: generated typed client, database types, preview session storage.
- `src/config/`, `src/assets/`, `public/`: rewards/themes, bundled media, static files and Universal Link association file.
- `ios/App/App/`, `ios-config/`: partial Capacitor iOS shell, Swift/Objective-C HealthKit plugin, permissions and entitlements template.
- `watch/TapFitWatch/`: SwiftUI watch app/extension and HealthKit/WatchConnectivity controller.
- `src/ble/`, `src/pairing/`, `firmware/`: BLE clients, legacy pairing protocol, Espruino Puck firmware and manifest.
- `scripts/`: firmware/version utilities and legacy local iOS workflows.
- `supabase/migrations/`, `supabase/functions/`, `supabase/functions-disabled/`: SQL history, active function sources, archived function sources.

## Local web development

Use Node.js 20+ (the locked Capacitor CLI requires it) and npm. Both `package-lock.json` (v3) and `bun.lockb` are committed; `package.json` has no package-manager declaration. The npm path below uses the existing npm lock without regenerating it:

```sh
npm ci --legacy-peer-deps
npm run dev
```

The legacy-peer flag bypasses existing peer conflicts, including React 18 versus `react-leaflet` 5's React 19 requirement; it does **not** establish runtime compatibility. Investigate dependency changes explicitly rather than upgrading React or rewriting either lockfile incidentally. These commands have not been exercised for this documentation handoff.

`vite.config.ts` sets port 8080. Available scripts, exactly as committed:

```sh
npm run build       # vite build -> dist/
npm run build:dev   # vite build --mode development
npm run lint        # eslint .
npm run preview     # vite preview
```

There is no package test, typecheck, or `ios:*` script. A Vite build is not a standalone TypeScript check. Old README examples using `pnpm ios:*` describe proposed setup, not currently available commands.

## Configuration and secrets — names only

**Client:** no required custom client environment-variable names are read by the committed source. In particular, there are no `import.meta.env.VITE_*` accesses. The generated Supabase client embeds publishable connection configuration; creating `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, or `VITE_SUPABASE_PROJECT_ID` variables alone will not reconfigure it. Coordinate connection changes through the existing generation/configuration workflow. Do not copy its values into handoff documents.

**Active edge runtime:** `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` are read by functions that use Supabase. Which are needed depends on the function; they are not web install prerequisites. Keep privileged credentials server-side.

**Feature-dependent active integrations:**

| Names | Source consumers |
| --- | --- |
| `OPENAI_API_KEY` | Food/machine/menu analysis, recipes, workout sessions, voice, insights, weight extraction |
| `LOVABLE_API_KEY` | `analyzeProduct`, `fitness-chat`, avatar/exercise/logo generation, `generateRecipesFromChat`, `generateWorkoutPlan`, background removal |
| `USDA_API_KEY` | `analyzeProduct` |
| `ELEVEN_LABS_API_KEY` | `elevenlabs-session`, `text-to-speech` |
| `ELEVEN_LABS_AGENT_ID_FEMALE`, `ELEVEN_LABS_AGENT_ID_MALE`, `ELEVEN_LABS_AGENT_ID_NEUTRAL` | `elevenlabs-session` agent selection |
| `PERPLEXITY_API_KEY` | `nutrition-web-lookup` |
| `SERPAPI_KEY` | `search-dish-images`, `yelp-reviews` |
| `YELP_API_KEY` | `yelp-reviews` |

**Archived-only names:** `RESEND_API_KEY` in disabled `sendWorkoutNotification`; `SUPABASE_SERVICE_ROLE` as a fallback in disabled `analyze_body`. Do not configure these as requirements for active features.

Firebase/avatar/NFT helpers also exist in `src/services/`; Firebase configuration is inline, not environment-driven. Their presence is not evidence that those integrations are provisioned. Never print or commit private keys, passwords, session tokens, or `.env` contents; never put server secrets in client code or `VITE_*` variables.

## Supabase boundary

The app uses the owner's external Supabase project for Auth, database/storage, RPCs, and edge calls. Reuse `supabase` from `@/integrations/supabase/client`; do not create parallel clients or manually rewrite generated database types.

**App-code changes, web builds, and Git pushes do not apply database migrations or deploy edge functions.** SQL in `supabase/migrations/` must be applied separately to the intended Supabase environment; functions in `supabase/functions/<name>/index.ts` must be deployed separately. Obtain explicit approval and verify the target before either operation. No migration or deployment is part of this handoff.

- `supabase/functions/` contains current source handlers for analysis, recipes, workout generation, coaching/voice, avatars/images, sharing and lookup. Deployed versions and configured secrets were not checked.
- `supabase/functions-disabled/` is an archive, including body-scan handlers, admin grants/replacement, chat processing and workout email notification, plus older duplicates of active functions. Do not deploy the archive or choose it over an active same-name handler.
- Check `supabase/config.toml` per function. `verify_jwt = false` means gateway JWT verification is off, **not** that the function is disabled or safely authorized. Preserve handler authentication/authorization, public-share token/expiry boundaries, CORS and data ownership; audit missing checks before expanding access. `adminUpsertAvatar` and `generateRecipesFromChat` explicitly enable gateway JWT verification.
- Browser route guards are not database authorization. Preserve RLS and server-side ownership/role checks; do not grant privileged access based solely on client-provided user IDs or UI visibility.

## Architecture, styling and invariants

- React 18, TypeScript, Vite 5/SWC, React Router 6, TanStack Query 5, Tailwind CSS 3. Preserve the existing **HashRouter**, one QueryClient and provider ancestry in `src/App.tsx`; add routes before `*`. Do not replace hash routing with browser-history routing without reviewing web/native links and redirects.
- Use the existing `@/` alias, feature hooks/services, UI primitives and `cn()` in `src/lib/utils.ts`. Preserve query invalidation and storage error handling where present. TypeScript strictness is intentionally off in the committed configs; do not enable it as unrelated cleanup.
- `src/index.css` defines semantic HSL tokens; `tailwind.config.ts` maps them into utilities. `src/styles/habits.css` adds scoped neon habit styling and is imported by `src/main.tsx`. Avoid Tailwind 4 syntax or global habit-style leakage.
- `src/config/gymThemes.ts` owns gym colors, gradients, logos, `logoScale` and `heroBackground`; `src/contexts/GymThemeContext.tsx` applies root CSS variables/body background and locally remembers the demo selection. `src/components/GymThemeSwitcher.tsx` selects themes; `src/components/TapFitApp.tsx` displays header branding. Preserve header sizing/non-overlap and avoid duplicating the gym logo in the dashboard banner. This is a theme demo, not proof of gym tenancy or partnerships.
- Preserve `persistSession`, `autoRefreshToken` and the trusted-origin preview storage broker in `src/integrations/supabase/previewAuthStorage.ts`. Never weaken its message origin/source checks. In `src/pages/Auth.tsx`, sanitize email/name, **not passwords**; security logging must not block login.
- XP values/scaling live in `src/config/gamerRanks.ts`; `src/hooks/useGamerRank.ts` calls `award_xp` and listens for `xpAwarded`. Keep successful activity persistence, reward awards and refresh events consistent. Review `src/hooks/useRetroactiveXP.ts` before changing backfill/deduplication behavior; do not blindly award historical activity twice.
- `src/hooks/useHabitReminders.ts` polls while the app runs; `src/services/habitNotificationService.ts` uses browser Notifications/audio. Do not promise closed-app push delivery or guaranteed background execution. Native/browser permissions and audio restrictions still apply.

## Native, watch and hardware compatibility

`capacitor.config.ts` uses Capacitor 7, `webDir: 'dist'`, configured iOS minimum 16.0, portrait mode and no active remote `server.url`. Native builds must embed a fresh web bundle rather than loading a remote site.

On macOS with Xcode, signing configured and a **complete local iOS project**, the documented sequence is:

```sh
npm run build
npx cap sync ios
npx cap open ios
```

The committed snapshot has iOS/watch source but **no tracked Xcode project/workspace or Podfile, and no Android project**. Obtain/reconstruct the missing native project deliberately; the commands above are conditional, not a guaranteed fresh-clone native build. Preserve custom Swift/plugin/watch sources when generating a shell. Installed Android packages do not establish a shipped Android app.

- Inspect `ios/App/App/Info.plist`, `ios-config/App.entitlements`, the Capacitor config and `public/.well-known/apple-app-site-association` together before changing signing or Universal Links. Existing bundle/domain declarations differ; do not silently replace them. HealthKit capabilities/usage strings, Bluetooth, NFC, camera/photo library, microphone, motion and location permissions matter; background Bluetooth/location modes must survive sync.
- `src/lib/tapfitHealth.ts` registers `TapfitHealth`; `ios/App/App/Plugins/TapfitHealth/` implements authorization, watch availability, start/stop workouts and heart-rate events. Watch availability requires both pairing and the watch app installed. Preserve the JS/Swift method names and `heartRate` payload (`bpm`, `timestamp`).
- `watch/TapFitWatch/.../WatchHealthController.swift` uses HKWorkoutSession/HKLiveWorkoutBuilder and WatchConnectivity to receive start/stop commands and transmit heart rate. Real validation needs a paired iPhone/Apple Watch, installed watch target, permissions and suitable signing. Browser `src/lib/tapfitHealth.web.ts` generates **mock** heart rate; `src/services/healthKitService.ts` also has simulated fallbacks. These are not medical measurements.
- `src/services/nfcService.ts` currently uses an NFC mock, while native app URL handlers are implemented in `src/main.tsx`/`src/App.tsx`. Do not equate simulated taps with verified physical NFC reading/writing. Coordinate deep-link formats with pairing and machine IDs.
- `src/ble/puckClient.ts` and `src/lib/blePair.ts` use Nordic UART BLE; `src/pairing/blePairer.ts` and `firmware/puck_handshake.js` use a separate legacy station handshake. They are not interchangeable. Preserve characteristic direction, packet/command numbering, rep/session reset semantics and scan/listener cleanup.
- `src/lib/version.ts` reports app 1.2.7; `package.json` still reports 0.0.0 and the iOS plist reports 1.2.7. Legacy version scripts can overwrite native version metadata; review before running.
- `src/lib/firmwareRegistry.ts` recommends firmware label 9.2 for app 1.2.7, mapped to `firmware/puck_v8.3_memory_optimized.js`. That file calls itself v8.3; the registry labels `puck_v8.2_app_1.2.7.js` 9.1 while `firmware/manifest.json` labels it 8.3. **Metadata is inconsistent and not a compatibility guarantee.** The recommended file's packet/command values and characteristic direction differ from `PuckClient`; inspect both before flashing or changing the protocol.
- Firmware targets Espruino Puck.js APIs (accelerometer, NRF BLE/NFC, buttons/LEDs) with tight memory constraints and 26 Hz sampling in the recommended source. Do not assume generic BLE tags, arbitrary boards or another Puck hardware revision work. Browser BLE support is limited and `blePair.ts` checks scan support; native/device validation is necessary.
- Legacy iOS sync/reset scripts can pull code, delete caches, change versions and copy entitlements. They also reference pnpm and missing package scripts. Read them first; do not use them as harmless default startup commands.