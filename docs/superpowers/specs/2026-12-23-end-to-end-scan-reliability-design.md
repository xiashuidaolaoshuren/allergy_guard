# AllergyGuard — End-to-End Scan Reliability

**Status:** Approved design, v1.0 (draft v0.1 approved on 2026-12-23)  
**Scope:** Camera scanning, allergen detection, multilingual processing, visual feedback, scan sessions, and history persistence.  
**Related:** [Roadmap for work outside this specification](../../../ROADMAP.md)

## 1. Purpose

Help users identify potential allergens in food labels and menus while communicating the limits of the analysis. Today, translated full-frame matching, untranslated line highlighting, and accumulated history can disagree. This design gives them a common source of detection evidence.

> Preserve valid allergen evidence, distinguish incomplete analysis from a negative result, and never claim that a product is safe based solely on text recognition.

A successful scan lets the user tell which allergens were flagged, why they were flagged, and what the scanner could not check. The result saved to history must be the result the user reviewed.

## 2. Agreed design decisions

| Decision | Direction |
|---|---|
| Scope | End-to-end scanning reliability |
| Interaction | Continuous, real-time scanning |
| Product boundary | Explicit review, save or discard; start the next product explicitly |
| Multiple sides | Accumulate evidence within one product session |
| Uncertainty | Separate strong and possible matches |
| Incomplete analysis | Allow saving with a persistent incomplete status and reasons |
| History evidence | Retain minimal matched snippets and reasons |
| Privacy | Do not persist photographs or complete OCR transcripts |

Section 16 records the design defaults approved with the draft and the choices left to the builder. Approval of the design does not imply implementation or verification is complete.

## 3. Goals, exclusions, and unacceptable outcomes

### Goals

- Reduce missed allergens caused by translation, OCR errors, and destructive preprocessing.
- Reduce false positives caused by ambiguous food terms and indiscriminate fuzzy matching.
- Preserve multilingual evidence and explain why each allergen was flagged.
- Keep live warnings, highlights, review results, and history consistent.
- Support scanning multiple sides of a product without mixing consecutive products.
- Keep native-language matching useful offline and make missing capabilities visible.
- Preserve existing allergen profiles, aliases, and scan history.

### Outside this release

Cloud AI or LLM integration, barcode or external product database integration, recognition of food from images without readable text, additional OCR scripts, new built-in allergen categories, a dedicated performance optimization project, and redesigns of unrelated screens are outside this specification. Medical diagnosis and certification of food safety are not product goals.

### Unacceptable outcomes

- Calling a product safe because no keyword matched.
- Losing a native-language finding because translation produced a different result.
- Treating a recipe assumption as equivalent to an explicitly listed ingredient.
- Showing a green box for text with unresolved evidence.
- Saving a result different from what the user reviewed.
- Requiring a network connection for all scanning.
- Deleting existing user data during a database upgrade.

## 4. Processing architecture

The scanner produces a common set of detection evidence. Each consumer uses that evidence at the appropriate scope: current frame, active product, or frozen review.

| Stage | Responsibility | Output |
|---|---|---|
| 1. Frame acquisition | Capture and throttle frames | Camera frame |
| 2. OCR | Recognize text and coordinates | Structured OCR document |
| 3. Normalization | Correct formatting and identify food phrases | Normalized candidates with source positions |
| 4. Native matching | Evaluate original-language evidence | Native matches |
| 5. Translation | Translate supported foreign-language text | Translated candidates and status |
| 6. Translated matching | Evaluate translated candidates | Translated matches |
| 7. Evidence resolution | Merge, classify, and deduplicate | Frame analysis |
| 8. Session aggregation | Accumulate evidence for one product | Session analysis |
| 9. Presentation | Show warnings, overlays, and review | User-visible results |
| 10. Persistence | Save the immutable reviewed result | Historical record |

Retain Kotlin, XML, CameraX, ML Kit, Room, and MVVM. The following names describe responsibilities, not a mandatory class structure.

| Proposed component | Responsibility |
|---|---|
| `CameraFrameAnalyzer` | Camera frames and OCR |
| `OcrTextNormalizer` | Normalization and split-word reconstruction |
| `FoodTermDictionary` | Multilingual terminology and compound phrases |
| `TranslationManager` | Language identification and translation availability |
| `AllergenMatchEngine` | Exact, derivative, alias, and approximate matches |
| `DetectionEvidenceResolver` | Classification and conflict resolution |
| `ScanSessionManager` | Product boundaries and accumulated findings |
| `CameraScanViewModel` | Coordinate scanning and expose UI state |
| `OverlayView` | Render spatial evidence |
| `ScanHistoryRepository` | Persist and retrieve reviewed scans |

## 5. Detection evidence

### 5.1 Evidence is the primary result

An allergen name alone cannot explain a finding or identify its location. For example, given “Ingredients: sugar, cocoa powder, whey powder, salt”, the scanner should produce the following evidence:

| Attribute | Example |
|---|---|
| Allergen | Milk |
| Original phrase | Whey powder |
| Matched term | Whey |
| Classification | Strong |
| Reason | Recognized milk derivative |
| Source | Original OCR |
| Source language | English |
| Source location | Corresponding OCR line and coordinates |
| Translation required | No |

The user can then see **Milk detected — “Whey powder” is a milk-derived ingredient.** The chip, overlay, review, and history use this same evidence. The historical subset is specified in section 11.

### 5.2 Strength and reason

A **strong match** is direct textual evidence of an allergen or recognized derivative, not laboratory confirmation of its presence. A **possible match** is indirect, ambiguous, or approximate evidence. The reason must be understandable without knowing how the matcher works.

| Reason | Example | Presentation |
|---|---|---|
| Exact allergen name | Milk | Strong |
| Recognized derivative | Casein | Strong |
| Exact multilingual synonym | 花生 | Strong |
| Exact custom alias | User-defined term | Strong |
| Recognized compound ingredient | Peanut butter → Peanuts | Strong |
| Precautionary statement | May contain milk | Explicit precautionary warning; retain the qualifier |
| Translation-derived match | Lait → Milk | Possible unless corroborated |
| OCR reconstruction | Pea nut → Peanut | Possible unless corroborated |
| Fuzzy match | Peenut → Peanut | Possible |
| Recipe inference | Cake → Eggs | Possible |

Evidence strength and the meaning of a statement are distinct. An exact reading of “May contain milk” is evidence of a precautionary statement. It must never be presented as “Contains milk”.

### 5.3 Resolution rules

- Merge repeated findings for one allergen without losing distinct supporting reasons.
- Display strong evidence ahead of possible evidence for the same allergen. Make supporting reasons available during review.
- Do not erase earlier evidence because a later frame has no match.
- Show conflicting evidence or explicitly identify uncertainty.
- Repetition of the same weak OCR match does not by itself make it strong.

## 6. Multilingual recognition and food terminology

### 6.1 Preserve original evidence

Keep original OCR text available during analysis. Normalization and translation add candidates; they do not replace the original. Always evaluate native-language evidence, including when translation succeeds and already found matches.

For example, if OCR reads `牛奶、花生` and an imperfect translation returns only “Milk”, native matches for Milk and Peanuts must both survive. Translation failure must not disable native matching.

### 6.2 Recognize phrases without destroying source text

Replace sequential substitutions with recognition of food concepts linked to original phrases and positions. Prefer the longest applicable expression where phrases overlap. Keep Traditional and Simplified Chinese variants where defined. A compound can have multiple legitimate associations, but the meaning of a shorter substring must not override the compound.

| Recognized phrase | Canonical concept | Relevant association |
|---|---|---|
| 魚蛋 / 鱼蛋 | Fish ball | Fish |
| 咖喱魚蛋 | Curry fish ball | Fish |
| 墨魚丸 / 墨鱼丸 | Squid ball | Molluscs |
| 牛丸 | Beef ball | Beef |
| 豆漿 / 豆浆 | Soy milk | Soybeans |
| 花生醬 / 花生酱 | Peanut butter | Peanuts |
| 蝦餃 / 虾饺 | Shrimp dumpling | Crustaceans |
| 芝麻糊 | Sesame paste | Sesame |
| 芝士 | Cheese | Milk |

These associations describe food concepts, not complete recipes. Recognizing `墨魚丸` must not classify squid as ordinary fish or crustaceans. Recognizing a concept does not add a built-in profile category; corresponding custom profiles remain supported.

### 6.3 Translation availability

| Situation | Required behavior |
|---|---|
| Model available | Evaluate native and translated candidates |
| Model downloading | Continue native matching; indicate incomplete translation |
| Model unavailable offline | Continue native matching and explain the limitation |
| Translation failure | Preserve findings and report incomplete analysis |
| Unsupported language | Attempt applicable native matching without claiming full coverage |
| Ambiguous language | Do not assume the content is English |
| Mixed-language text | Preserve evidence from all recognized language segments |

Keep translated matches associated with OCR lines or segments where feasible. If a match cannot be localized reliably, show the general warning without inventing coordinates or implying the source text is clear of allergens.

## 7. Matching behavior

### 7.1 Priority

Resolve conflicting interpretations in this order: recognized compound phrases, exact canonical names, exact derivatives and multilingual synonyms, exact custom aliases, controlled OCR reconstruction, approximate matching, then recipe inference. Priority does not stop the search for independent allergens.

### 7.2 Ingredient context

| Input | Required interpretation |
|---|---|
| Milk powder | Strong Milk evidence |
| Whey powder | Strong Milk derivative evidence |
| Peanut butter | Strong Peanuts; no Milk inference from “butter” alone |
| Soy milk | Strong Soybeans; no Milk inference from “milk” alone |
| Almond milk | Strong Tree Nuts; no Milk inference from “milk” alone |
| Rice flour | No Wheat inference from “flour” alone |
| Cake | Possible Milk and Eggs |
| Fish cake | Fish evidence; suppress generic cake inference for this phrase |
| Fish cake and chocolate cake | Evaluate the two phrases independently |
| Peanut butter with milk powder | Preserve both Peanuts and Milk |

Apply exceptions only to the relevant phrase, never globally across the frame. Suppressing an unsupported inference is not a claim of absence.

### 7.3 Dietary and precautionary claims

| Text | Interpretation |
|---|---|
| Contains milk | Explicit ingredient warning |
| May contain milk | Precautionary exposure warning |
| Made in a facility processing milk | Precautionary exposure warning |
| Milk-free | Absence claim, not positive ingredient evidence |
| Dairy-free | Absence claim, not proof of safety |
| Dairy-free, ingredients: whey | Preserve Milk warning and flag the conflict |

An absence claim must never globally override a positive finding. If the scope of negation is unclear, communicate uncertainty rather than silently discarding potential evidence.

### 7.4 OCR reconstruction

Recover candidates such as `Pea nut` → Peanut, `PeAnu t` → Peanut, `Mil k` → Milk, `Glut en` → Gluten, and `花 生` → 花生. Consider a hyphenated `Pea-` followed by `nut` on another line only where the layout supports continuation. Use token proximity, source layout, and known terminology. Preserve source coordinates and do not indiscriminately concatenate words.

### 7.5 Fuzzy matching

Levenshtein distance may be retained, but approximate matches are not conclusive. Prefer exact recognized ingredients over conflicting approximate interpretations of the same token. Avoid fuzzy matching short ambiguous words, consider common OCR confusions, and retain the reason for approximate matches.

Prevent collisions including Butter → Wheat via “batter”, Batter → Milk via “butter”, Heat → Wheat, and Break → Wheat via “bread”. The exact thresholds and algorithm are delegated subject to these outcomes.

## 8. Scan session lifecycle

### 8.1 States

| State | Behavior |
|---|---|
| `INITIALIZING` | Load enabled allergens and prepare recognition |
| `SCANNING` | Process frames and accumulate evidence |
| `REVIEWING` | Freeze the current result for inspection |
| `SAVING` | Persist the reviewed snapshot |
| `COMPLETED` | Confirm the save and offer a new scan |
| `ERROR` | Explain the failure and provide recovery actions |

Completeness is independent of lifecycle. Users may review and save an incomplete analysis.

### 8.2 Start and scan

Load the active profile and selected OCR script before reporting results. While loading, never report a negative finding. If no allergens are enabled, prompt the user to configure the profile. Hold the profile fixed for the product session.

Accumulate distinct evidence across multiple sides of one product. Keep session findings visible separately from current-frame highlights. Blank frames do not erase evidence. Bound session memory without dropping distinct warnings. Do not infer a product change automatically.

### 8.3 Review

Replace **Save scan** on the camera screen with **Review scan**. On review:

1. Stop accepting new frames into the result.
2. Resolve or explicitly account for analysis already in progress.
3. Freeze one immutable snapshot.
4. Show strong and possible findings, reasons, and unresolved limitations.
5. Offer **Resume scanning**, **Save** (or **Save incomplete scan**), and **Discard**.

Example review:

> **Detected allergens**  
> Milk — “Whey powder”, milk derivative  
> Peanuts — “花生”, direct Chinese synonym
>
> **Possible allergens**  
> Eggs — “Cake”, common recipe ingredient
>
> **Analysis incomplete**  
> Some French text could not be translated. Additional allergens may not have been detected.
>
> Resume scanning · Save incomplete scan · Discard

Resume continues the same product. Discard ends the session without creating a record.

### 8.4 Save and start another product

Save exclusively from the reviewed snapshot. Location retrieval must not modify findings. Permission denial must not block saving. Repeated taps cannot create duplicate records. On failure, preserve the reviewed result for retry.

After saving, wait for the user to start another product. Starting a new session clears accumulated findings, overlays, unresolved limitations, pending frame associations, temporary OCR text, and the previous session identity. Reject late results from closed or replaced sessions.

## 9. Analysis completeness

Findings and completeness are independent. Never hide a positive finding behind an incomplete-analysis message.

| Findings | Coverage | User-facing interpretation |
|---|---|---|
| Strong | Complete | Allergens detected |
| Possible only | Complete | Possible allergens detected |
| None | Complete | No enabled allergens detected in recognized text |
| Strong | Incomplete | Allergens detected; additional text unchecked |
| Possible only | Incomplete | Possible allergens detected; analysis incomplete |
| None | Incomplete | Unable to fully analyze this scan |
| No usable text | Unavailable | No readable text detected |
| No active allergens | Unavailable | Configure your allergy profile |

**Complete** means the scanner successfully processed the relevant recognized text it received. It does not establish that the entire physical label was captured, every character was read correctly, every ingredient was understood, or the product is safe to consume.

Clear an unresolved limitation only after successfully reanalyzing the affected content. Neither an unrelated successful frame nor finishing a model download retroactively completes earlier analysis. Keep unresolved limitations visible in Review.

## 10. Visual feedback

| Treatment | Meaning |
|---|---|
| Red outline | Strong allergen evidence |
| Amber outline | Possible allergen evidence |
| Neutral outline | Recognized text without identified evidence |
| Distinct unresolved indicator | Text requiring further analysis |
| No outline | No usable spatial evidence |

Replace green boxes with neutral outlines. Use text, labels, or icons as well as color. Warning chips represent the session; bounding boxes represent the current frame. If the front showed Milk and the back shows Peanuts, highlight Peanuts on the back and retain both warnings in the session area.

Use precise status text such as “Loading allergy profile…”, “Scanning label text…”, “Translation model downloading — analysis limited”, “Some text could not be checked”, or “No enabled allergens detected in recognized text”. Remove “Safe” as a scan verdict, including from history and map markers. Status text must not obscure existing findings.

## 11. History and persistence

### 11.1 Stored information

A scan record needs a unique identifier, timestamp, completeness, any reasons for incomplete analysis, associated evidence, and optional location. For each finding, retain the allergen name at scan time, classification, minimal matched snippet, reason, detection source, and language. Do not reinterpret past findings using a later profile.

### 11.2 Privacy and retention

Keep only the shortest useful phrase or context needed to explain a finding. Do not persist photos, video, full OCR transcripts, unrelated background text, or unbounded debug output containing captured text. Deleting a scan deletes its evidence. Exclude scan evidence and location from automatic cloud backup unless a future backup feature obtains explicit opt-in.

### 11.3 Existing data

Preserve existing Room data without destructive migration. Preserve positive historical allergen names with evidence details marked unavailable. Represent historical negatives as “No allergens recorded” with unknown completeness. Do not invent evidence or mark legacy records fully analyzed. Preserve custom allergens, aliases, and existing locations.

### 11.4 Map

Distinguish strong and possible findings, retain incomplete indicators, and remove “Safe” verdicts. The allergen-only filter includes both strong and possible findings. Scans without coordinates remain accessible in history.

## 12. Failure handling

| Scenario | Required behavior |
|---|---|
| Camera permission denied | Explain the requirement and allow retry |
| Location permission denied | Continue scanning and saving without location |
| OCR model unavailable | Explain the recognition limitation |
| Blank frame | Preserve the current session without reporting a clean negative |
| OCR processing failure | Preserve findings and indicate failure |
| Translation unavailable | Continue native matching and mark limitations |
| Translation download failed | Allow retry without losing the session |
| Profile loading | Prevent premature negative results |
| No enabled allergens | Prompt profile configuration |
| Camera switched | Reject stale results from the previous camera |
| OCR script changed | Reject stale recognition while preserving valid session evidence |
| App temporarily backgrounded | Stop processing frames; preserve the active session where possible |
| Database write failed | Retain the reviewed snapshot for retry |
| Duplicate save request | Prevent duplicate records |
| Late translation result | Reject it if the session is frozen, closed, or replaced |

## 13. Non-functional requirements

- **Reliability:** Findings must be traceable to evidence. Classifications must agree across views. Errors must not become successful negatives. Sessions must remain isolated.
- **Responsiveness:** Keep OCR, translation, matching, and database work off the UI thread. Bound frame processing and session memory. Deduplicate pending model downloads. Retain current throttling unless profiling supports a change.
- **Offline operation:** Use installed models offline. Native dictionary matching must not require connectivity. Explain missing models instead of silently reporting negative results.
- **Maintainability:** Make matching independently testable without a camera. Keep terminology separate from algorithm logic. New synonyms must not require UI changes.

## 14. Acceptance criteria

### Ingredient detection

| ID | Input | Expected outcome |
|---|---|---|
| AC-01 | `Milk powder` | Strong Milk evidence |
| AC-02 | `Whey protein` | Strong Milk derivative evidence |
| AC-03 | `Butter` | Milk; no fuzzy Wheat collision |
| AC-04 | `Peanut butter` | Peanuts; no Milk or Wheat inference from the compound alone |
| AC-05 | `Soy milk` | Soybeans; no Milk inference from the compound alone |
| AC-06 | `Rice flour` | No Wheat inference from flour alone |
| AC-07 | `Cake` | Possible Milk and Eggs |
| AC-08 | `Fish cake and chocolate cake` | Independent interpretation of both phrases |
| AC-09 | `May contain peanuts` | Precautionary Peanut warning |
| AC-10 | `Dairy-free; ingredients: whey` | Preserve Milk evidence and indicate conflict |

### Multilingual recognition

| ID | Input | Expected outcome |
|---|---|---|
| AC-11 | `咖喱魚蛋` | Fish detected without requiring translation |
| AC-12 | `墨魚丸` | Squid recognized without incorrectly inferring ordinary fish |
| AC-13 | `花生醬` | Peanuts detected |
| AC-14 | `豆漿` | Soybeans detected |
| AC-15 | `牛奶、花生` translated imperfectly to `Milk` | Preserve Milk and Peanuts |
| AC-16 | Foreign text with unavailable translation model | Explicit incomplete analysis |
| AC-17 | Translation-only allergen detection | Warning retained without misleading overlay |
| AC-18 | Mixed-language ingredient list | Preserve independent evidence across languages |

### OCR resilience

| ID | Input | Expected outcome |
|---|---|---|
| AC-19 | `Pea nut` | Recover Peanut candidate |
| AC-20 | `Mil k` | Recover Milk candidate |
| AC-21 | `花 生` | Recover Peanut candidate |
| AC-22 | `Peenut` | Possible Peanut match |
| AC-23 | `Heat` | No unsupported Wheat match |
| AC-24 | Blank frame after a positive detection | Retain existing session findings |

### Session and persistence

| ID | Scenario | Expected outcome |
|---|---|---|
| AC-25 | Scan front and back of one product | Accumulate evidence from both sides |
| AC-26 | Enter Review while frames continue arriving | Reviewed snapshot remains stable |
| AC-27 | Save while location lookup is pending | Saved findings match reviewed result |
| AC-28 | Start another product | No previous-product evidence remains |
| AC-29 | Discard a scan | No historical record created |
| AC-30 | Save incomplete analysis | Persistent incomplete status and reasons |
| AC-31 | Database save fails | Reviewed scan remains available for retry |
| AC-32 | Repeated save presses | Exactly one record created |
| AC-33 | Existing database upgraded | Preserve profiles, aliases, and scan history |
| AC-34 | No allergens enabled | No negative safety conclusion |
| AC-35 | Delete scan | Associated evidence is removed |
| AC-36 | Display historical negative scan | No “Safe” label appears |

## 15. Verification requirements

Automated regression coverage must use production dictionaries, not just simplified test dictionaries. Cover compound phrases, multilingual terms, evidence merging, fuzzy collisions, negation and precautionary statements, classification, session transitions, asynchronous save consistency, data migration, and incomplete-analysis propagation.

Verify on physical devices under varied lighting, with mixed-language labels, offline operation, multiple sides of a product, and camera overlay alignment. The acceptance criteria describe expected outcomes, not results of testing already performed.

## 16. Approved defaults and delegated choices

The approved draft adopts neutral rather than green overlays, possible status for uncorroborated translation and fuzzy hits, independent native matching, clearly labeled recipe inference, and structured multilingual phrase recognition. The session uses a fixed profile; unresolved content requires successful reanalysis. Preserve legacy history with unknown completeness, exclude evidence and location from automatic cloud backups, and defer new built-in categories.

The builder may choose the specific matching algorithms and thresholds, dictionary representation, internal component boundaries, database schema and relationships, serialization, and coroutine orchestration. Those choices must preserve the behavior and acceptance criteria above. Detailed implementation sequencing belongs in a separate plan.
