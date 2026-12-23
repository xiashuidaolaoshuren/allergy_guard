# AllergyGuard roadmap

**2026-12-23 · Product direction, not a delivery schedule**

The [end-to-end scan reliability design](docs/superpowers/specs/2026-12-23-end-to-end-scan-reliability-design.md) is approved. Everything after that milestone is proposed, not committed. Each follow-up needs its own scope and acceptance criteria before implementation. The order reflects dependencies and user impact, not release dates.

## Current milestone — Make a scan trustworthy

A user can scan multiple sides of one product, understand each warning and any unchecked text, and save exactly what they reviewed. The release is ready when the [36 acceptance criteria](docs/superpowers/specs/2026-12-23-end-to-end-scan-reliability-design.md#14-acceptance-criteria) and [device verification requirements](docs/superpowers/specs/2026-12-23-end-to-end-scan-reliability-design.md#15-verification-requirements) have been satisfied.

These requirements **must not be deferred** to the roadmap: correct handling of the specified multilingual phrases, native matching without a network, visible missing-model limitations, bounded session memory, deduplicated pending downloads, non-destructive migration, minimal evidence retention, and consistent history and map verdicts.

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

- Prioritize one script at a time using observed demand and evaluation coverage. Candidates from the [technical report](REPORT.md#4-future-improvements) include Arabic, Devanagari, and Cyrillic; verify actual OCR engine support before promising any of them.
- Evaluate recognition quality, mixed-script segmentation, reading order, overlay alignment, model size, device compatibility, offline availability, and local terminology. Include right-to-left text where relevant.
- Integrate verified capabilities into the readiness display from R3. Document unsupported combinations rather than offering a nonfunctional selector.

**Exit evidence:** Each newly offered script passes a representative native-language label set, mixed-language and missing-model cases, and physical-device overlay checks. Translation availability alone is not sufficient.

## Explore only after a separate product decision

| Candidate | Evidence required before committing |
|---|---|
| Barcode and external product lookup | Demonstrate value beyond OCR. Specify source, freshness, regional formulation differences, offline fallback, and how to show conflicting package information without overriding the visible label. |
| AI-assisted ingredient interpretation | Identify misses that reviewed dictionaries and phrase rules cannot address. Compare against R1, including unsupported inferences. Prefer on-device evaluation; cloud processing requires separate consent, privacy, and retention decisions. Never silently send scans to a service. |
| Recognition from photos without readable text | Establish a useful purpose that does not imply knowledge of hidden ingredients or absence of allergens. Keep visual guesses separate from label evidence. |
| Profile, history, settings, or map redesign beyond scan reliability | Identify a specific usability problem and validate the proposed interaction. Do not postpone the warning and status changes required by the first specification. |
| Optional backup or device transfer | Establish demand and specify opt-in, data selection, deletion, and restore behavior. Keep evidence and location excluded from automatic cloud backup under the current design. |

## Product boundaries

Medical diagnosis, certification that a product is safe to eat, and treating a missing warning as proof of absence are not future milestones. Additional languages, databases, or models do not change those limits.
