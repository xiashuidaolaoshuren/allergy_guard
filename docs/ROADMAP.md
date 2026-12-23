# AllergyGuard roadmap

**2026-12-23 · Product direction, not a delivery schedule**

The [end-to-end scan reliability design](superpowers/specs/2026-12-23-end-to-end-scan-reliability-design.md) is approved. Everything outside that milestone is proposed, not committed. Each follow-up needs its own scope and acceptance criteria before implementation. The order reflects dependencies and user impact, not release dates. Suggested sequence: C1 and F1 now, F2 alongside the matching work, then U1, then F3. The letters and numbers are labels, not a combined priority order.

## Current milestone — Make a scan trustworthy

A user can scan multiple sides of one product, understand each warning and any unchecked text, and save exactly what they reviewed. The release is ready when the [36 acceptance criteria](superpowers/specs/2026-12-23-end-to-end-scan-reliability-design.md#14-acceptance-criteria) and [device verification requirements](superpowers/specs/2026-12-23-end-to-end-scan-reliability-design.md#15-verification-requirements) have been satisfied.

These requirements **must not be deferred** to the roadmap: correct handling of the specified multilingual phrases, native matching without a network, visible missing-model limitations, bounded session memory, deduplicated pending downloads, non-destructive migration, minimal evidence retention, and consistent history and map verdicts.

## Alongside the current milestone — Small changes that help the rewrite

These are separate from the reliability design and are not part of its acceptance criteria.

### C1. Remove dead weight and fix the profiler

**Outcome:** A smaller codebase that builds on other machines and can measure its own performance.

- Fix the OCR profiler. It looks up a `BuildConfig` class that the build does not generate, so it never logs, even in debug builds. Enable `buildConfig` and remove the reflection. R1 depends on these measurements. Keep captured text out of the logs.
- Remove the boot reminder, its receiver, and the boot permission. It is described as daily but fires only when the phone restarts. **Check first that coursework grading no longer needs it.**
- Remove the allergen alert notification channel, which nothing posts to.
- Remove the unused Navigation and LiveData dependencies, `shouldEmitAlert` and its tests, the two example tests, unused strings, the two unused logo drawables, and unused DAO and ViewModel methods.
- Move the hardcoded JDK path out of the committed `gradle.properties` into user-level Gradle configuration.
- Update the [README](../README.md) and [technical report](../REPORT.md) where they describe removed behavior.

**Exit evidence:** The debug build succeeds on a machine without that JDK path, the remaining tests pass, and the profiler logs a summary on a device.

### F1. Your own aliases for built-in allergens

**Outcome:** A user can add a term such as “lait” to Milk. The matcher already combines aliases for every allergen; only the dialog limits them to custom ones.

- Show the built-in synonyms and the user's aliases together, and let the user add and remove only their own.
- Treat an alias like any other exact custom alias in the reliability design.

**Exit evidence:** An alias added to a built-in allergen raises its warning, survives an app restart, and can be removed.

### F2. Scan a photo or screenshot

**Outcome:** A user can pick an image, or share one into the app, and check the text in it, such as an online menu or product page.

- Use the same detection evidence, Review screen, and completeness rules as a camera scan. Do not keep a copy of the image.
- Build it with the new matching engine so R1 has repeatable image inputs.

**Exit evidence:** The same image produces the same findings on repeated runs, an image without readable text never reads as a clean negative, and no image is stored.

## After those — Redesign the interface

This comes after the items above, so the Review screen, the warning states, and the new alias and photo entry points exist before they are styled.

### U1. UI redesign

**Outcome:** The screens look consistent, and starting a scan, managing allergies, and checking history take less effort.

- Start by listing the specific usability problems, then agree mockups before building.
- Cover home, manage allergies, history, map, and settings, plus shared colors, typography, spacing, and icons. Restyle the scan and Review screens without changing the behavior, warning states, or wording set by the reliability design.
- Keep XML and ViewBinding. Moving to Jetpack Compose needs a separate decision.
- Never rely on color alone. Support large text, screen readers, and the dark theme.
- Later features (F3–F6) use the new styles.

**Exit evidence:** Approved mockups, device screenshots in light and dark themes, large-text and TalkBack checks, and the current milestone's acceptance criteria still passing.

## Next features

### F3. Allergy card for restaurants

**Outcome:** An offline, full-screen card states the user's allergies in the local language, for when there is no label to scan.

- Use fixed, human-checked phrases. Never machine-translate the card, and do not offer a language without reviewed wording.
- Decide how custom allergens appear, since they have no reviewed translation.

**Exit evidence:** Each offered language has wording checked by a fluent reader and displays in airplane mode.

### F4. Vibrate on detection

**Outcome:** A user can turn a package without watching the screen.

- Give one distinct buzz for each new strong match in a session. Do not repeat it on every frame, and let the user turn it off.

**Exit evidence:** A device check shows one buzz per new allergen and none when the setting is off. The absence of a buzz must not be presented as a clear result.

### F5. Teach it from Review

**Outcome:** A user taps a missed word and assigns it to an allergen. Depends on the Review screen and F1.

- Only add terms. Do not offer “stop warning me”, which could hide a real allergen later.

**Exit evidence:** The added term is matched in the next scan and can be removed.

### F6. Family profiles

**Outcome:** One scan shows who each warning affects. Start after the reliability milestone, because it changes the database and session rules.

- Define how existing allergens and history migrate, and how the active profiles are chosen for a session.

**Exit evidence:** Migration preserves existing data, and each finding names the affected people without hiding any warning.

## Next — Measure reliability and close coverage gaps

### R1. Real-label evaluation and performance

**Outcome:** Changes to recognition speed or terminology can be judged against both missed warnings and false alarms.

- Establish a repeatable set of synthetic or permission-cleared labels and menus. Include multilingual packaging, crowded menus, glare, curved labels, split words, and known ingredient collisions. Do not collect users’ live camera feeds.
- Measure missed and incorrect findings by language and evidence type, incomplete-scan rates, time to first warning, sustained memory use, and battery impact on representative devices.
- Use the measurements to choose between translator reuse, precompiled dictionaries, bounded edit-distance checks, duplicate-frame suppression, and adaptive frame cadence. Avoid optimizations that skip a newly visible ingredient when the user turns a package.

**Exit evidence:** A reproducible baseline and before/after device results. Any proposed speedup must preserve the first specification’s acceptance cases and disclose changes in missed findings and false alarms.

### R2. Regional terminology and additional allergen profiles

**Outcome:** Users can select additional relevant allergens and recognize more regional food terms without relying on broad substring matches.

- Prioritize gaps from R1. Consider molluscs separately from fish and crustaceans, followed by regional needs such as mustard, celery, and lupin.
- Extend Cantonese menu vocabulary and Traditional/Simplified Chinese, Japanese, Korean, and other supported-language ingredient terms. Record each term’s meaning, variants, ambiguous uses, and counterexamples.
- Define how a new built-in category coexists with an existing custom allergen of the same name. Preserve aliases, enabled choices, and prior history without silently expanding a user’s profile.

**Exit evidence:** Each added category has reviewed terminology, positive and negative examples, migration coverage, and a clear user choice. For example, a user can enable molluscs independently of Fish and get the appropriate warning for `墨魚丸`.

## Then — Make travel and offline use predictable

### R3. Offline travel packs for existing scripts

**Outcome:** Before leaving Wi-Fi, a traveler can verify which labels the phone can recognize and translate offline.

- Distinguish OCR script readiness from translation model readiness. Show what is installed, what is missing, and the estimated download size where available.
- Offer user-selected language packs with download, progress, retry, removal, and storage controls. Handle interrupted downloads and insufficient space.
- Provide an offline readiness check. A downloaded translator alone must not imply that the camera can read the corresponding script.

**Exit evidence:** On a fresh device, install a supported pack, switch to airplane mode, and scan a representative label. Remove a required model and verify the capability gap is reported without losing native findings.

### R4. Additional OCR scripts

**Outcome:** Expand beyond Latin, Chinese, Japanese, and Korean only where on-device recognition is demonstrably useful.

- Prioritize one script at a time using observed demand and evaluation coverage. Candidates from the [technical report](../REPORT.md#4-future-improvements) include Arabic, Devanagari, and Cyrillic; verify actual OCR engine support before promising any of them.
- Evaluate recognition quality, mixed-script segmentation, reading order, overlay alignment, model size, device compatibility, offline availability, and local terminology. Include right-to-left text where relevant.
- Integrate verified capabilities into the readiness display from R3. Document unsupported combinations rather than offering a nonfunctional selector.

**Exit evidence:** Each newly offered script passes a representative native-language label set, mixed-language and missing-model cases, and physical-device overlay checks. Translation availability alone is not sufficient.

## Explore only after a separate product decision

| Candidate | Evidence required before committing |
|---|---|
| Barcode and external product lookup | Demonstrate value beyond OCR. Specify source, freshness, regional formulation differences, offline fallback, and how to show conflicting package information without overriding the visible label. |
| AI-assisted ingredient interpretation | Identify misses that reviewed dictionaries and phrase rules cannot address. Compare against R1, including unsupported inferences. Prefer on-device evaluation; cloud processing requires separate consent, privacy, and retention decisions. Never silently send scans to a service. |
| Recognition from photos without readable text | Establish a useful purpose that does not imply knowledge of hidden ingredients or absence of allergens. Keep visual guesses separate from label evidence. |
| Optional backup or device transfer | Establish demand and specify opt-in, data selection, deletion, and restore behavior. Keep evidence and location excluded from automatic cloud backup under the current design. |

## Product boundaries

Medical diagnosis, certification that a product is safe to eat, and treating a missing warning as proof of absence are not future milestones. Additional languages, databases, or models do not change those limits.
