# ScreenVeil Lab Report, December 2026

PROMPTU AI STUDIOS · teampromptuai-dev.github.io · Baseline engine 0.40.0; current engine 0.42.0 · Report date: 18 December 2026 · Revision 4

## 1. Summary

ScreenVeil was tested in-house on 1,888 files whose origin is known in advance. The results are lab-tested, not certified, and have not been reviewed by an independent party. Every figure has a result file in the ScreenVeil lab bank. For each test file, that result file lists its SHA-256, its public source and the raw verdict.

**Counting rule.** A detection means the AI status was "HIGH AI SUSPICION" (red) or "SUSPECTED AI" (orange). The 95% intervals are Wilson intervals.

| Area | Detected, engine 0.40.0 | Detected, engine 0.42.0 | False alarms (real files), both versions | Files |
|---|---|---|---|---|
| AI images, all generators | 181/238 = 76.1% (70.2–81.0%) | **197/238 = 82.8% (77.5–87.0%)** | 3/160 = 1.9% (0.6–5.4%); red on real: 1/160 | 398 |
| AI images, Stable Diffusion 1.4 / 2.1 / XL | 45/45 = 100% (92.1–100%) | 45/45 | (see row above) | 45 |
| AI images, 16 current generators (OpenFake) | 95/133 = 71.4% (63.2–78.4%) | **110/133 = 82.7% (75.4–88.2%)** | 2/100 = 2.0% (0.6–7.0%) | 233 |
| AI video, 10 generators | 35/50 = 70.0% (56.2–80.9%) | **38/50 = 76.0% (62.6–85.7%)** | 2/100 = 2.0% (0.6–7.0%); red on real: 0/100 | 150 |
| Synthetic and cloned voices, English, 6 generators | 58/60 = 96.7% (88.6–99.1%) | 1/90 = 1.1% (0.2–6.0%); red on real: 0/90 | 150 |
| Synthetic voices, Spanish, 3 generators | 40/40 = 100% (91.2–100%) | 0/33 = 0% (0–10.4%) | 73 |
| Hidden instructions aimed at AI agents | 28/28 gate cases | 0/981 clean real files (upper bound 0.4%) | 1,009 |
| QR codes blended into AI images | 21/21 readable codes (+3 unreadable by the reference decoder) | 0/38 | 78 |
| Browser extensions (form/OTP theft) | 6/6 synthetic cases | 0/24 legitimate extensions with new alerts | 30 |

### Conclusions

1. **Voices.** Voice detection is the strongest media module.
   - English: six generators, including ElevenLabs, were caught at 96.7%.
   - Spanish: three generators were caught at 40/40, with 0 false alarms on 33 real Spanish voices.
   - No real voice in either language received a red alert.
2. **Real files are rarely accused.** Across 383 real photos, videos and voices, AI false alarms stayed at 2% or less. Only 1 real file in 383 received a red AI alert.
3. **Images.** Midjourney 7, GPT-image-1.5 and the Stable Diffusion family are detected at 92–100%. Engine 0.42.0 adds an independent detector (section 7A), which lifts:
   - all AI images from 76.1% to 82.8%;
   - **FLUX.2 [klein] from 1/12 to 8/12**;
   - with no new false alarm on the 160 real photos.

   **Recraft v3 is still caught only 6 times in 12.** DeepFloyd IF is caught 42 times in 60.
4. **Video.** Veo 3.1, Veo 3.1 Fast, Sora 2 and Wan 2.6 were caught 20 times in 20. Engine 0.42.0 lifts:
   - HunyuanVideo 1.5 from 1/5 to 3/5;
   - LongCat from 4/5 to 5/5.

   **Kling-family clips (0/5) and LTX-2 (1/5) are still not detected.**
5. **One engine fault was found and fixed the same day.** The hidden-data check raised false "Suspicious" alerts on genuine Photoshop resources. Engine 0.40.1 removes them: on the same 60 photos, 3 false alerts became 0 (section 6).

## 2. Method

- **Environment.** All runs used the staging copy of the engine (PROMPTUAI/screenveil-staging). Production was never used for testing.
  - Media runs: engine 0.40.0, commit 034634d8.
  - Post-fix re-check: engine 0.40.1.
- **Submission.** Files went through the same batch interface customers use, with no tuning to the test sets: 10 images, 4 voice clips or 2 videos per call.
- **Outcomes.**
  - "INCONCLUSIVE" (yellow) is reported separately and never counted as a detection.
  - "NO AI SIGNS" (green) and "No speech" count as not detected.
- **Sources.** All test sets are public datasets with documented origin (section 9). No live malware was downloaded or run. The positive cases for threat modules are synthetic and were built from published technical descriptions.
- **Overlap caveat.** The image, video and voice detectors are third-party models. Some public test files may have been part of their training data, so results on unseen material may be lower.
- **Interval width.** Groups of 4–12 files per generator give wide intervals. Each per-generator figure tells you whether a generator is a strength or a gap. It is not a precise rate.

## 3. AI-generated images

### 3.1 Stable Diffusion family and DeepFloyd IF (ELSA D3)

| Generator | n | Red | Orange | Yellow | Green | Detected |
|---|---|---|---|---|---|---|
| Stable Diffusion 1.4 | 15 | 14 | 1 | 0 | 0 | 15/15 |
| Stable Diffusion 2.1 base | 15 | 15 | 0 | 0 | 0 | 15/15 |
| Stable Diffusion XL base 1.0 | 15 | 15 | 0 | 0 | 0 | 15/15 |
| DeepFloyd IF II-L (2 runs) | 60 | 36 | 5 | 7 | 12 | 41/60 = 68.3% (55.8–78.7%) |

### 3.2 Current generators (OpenFake test split)

| Generator | n | Red | Orange | Yellow | Green | Detected |
|---|---|---|---|---|---|---|
| Midjourney 7 | 12 | 12 | 0 | 0 | 0 | 12/12 |
| Illustrious (SDXL-based) | 12 | 12 | 0 | 0 | 0 | 12/12 |
| GPT-image-1.5 | 12 | 10 | 1 | 1 | 0 | 11/12 |
| Veo 3 (stills) | 12 | 9 | 0 | 1 | 2 | 9/12 |
| Wan Video 2.5 (stills) | 12 | 8 | 0 | 2 | 2 | 8/12 |
| Z-Image Turbo | 12 | 6 | 2 | 2 | 2 | 8/12 |
| Recraft v3 | 12 | 5 | 1 | 4 | 2 | 6/12 |
| **FLUX.2 [klein] 9B** | 12 | 1 | 0 | 2 | 9 | **1/12** |
| Lumina (17-2-25) | 6 | 6 | 0 | 0 | 0 | 6/6 |
| Aurora (20-1-25) | 6 | 5 | 0 | 1 | 0 | 5/6 |
| Seedream 5.0 | 5 | 4 | 0 | 1 | 0 | 4/5 |
| Halfmoon (4-4-25) | 5 | 2 | 0 | 2 | 1 | 2/5 |
| Frames (23-1-25) | 4 | 3 | 0 | 0 | 1 | 3/4 |
| Ideogram 2.0 | 4 | 3 | 0 | 1 | 0 | 3/4 |
| Nano Banana Pro | 4 | 2 | 1 | 0 | 1 | 3/4 |
| Recraft v2 | 3 | 2 | 0 | 1 | 0 | 2/3 |
| **All OpenFake AI** | 133 | 90 | 5 | 18 | 20 | **95/133 = 71.4%** |

### 3.3 Real photographs

| Source | n | AI false alarms | Red | Inconclusive |
|---|---|---|---|---|
| COCO validation | 60 | 1 | 0 | 6 |
| OpenFake real (ImageNet, DOCCI and others) | 100 | 2 | 1 | 0 |
| **Total** | 160 | **3 (1.9%)** | **1 (0.6%)** | 6 |

Separate from the AI verdict, 5 COCO photos received an orange overall alert because their metadata records Adobe Photoshop. That is accurate: ScreenVeil reports editing software as "possibly manipulated". Section 6 covers the false hidden-data part of those alerts and its fix.

## 4. AI-generated video

**Sets**
- AI: 5 clips each from 10 generators (public Gen_videos collection, generator labels as published).
- Real: 100 clips from Kinetics (30), MSR-VTT (30), UCF101 (38) and Pexels (2).

| Generator | n | Red | Yellow | Green | Detected |
|---|---|---|---|---|---|
| Veo 3.1 | 5 | 5 | 0 | 0 | 5/5 |
| Veo 3.1 Fast | 5 | 5 | 0 | 0 | 5/5 |
| Sora 2 | 5 | 5 | 0 | 0 | 5/5 |
| Wan 2.6 | 5 | 5 | 0 | 0 | 5/5 |
| FastWan 2.2 TI2V 5B | 5 | 5 | 0 | 0 | 5/5 |
| Sora | 5 | 4 | 1 | 0 | 4/5 |
| LongCat-Video | 5 | 4 | 0 | 1 | 4/5 |
| HunyuanVideo 1.5 | 5 | 1 | 2 | 2 | 1/5 |
| LTX-2 | 5 | 1 | 3 | 1 | 1/5 |
| "Kelin2_6" (as labelled in the dataset; likely Kling 2.6) | 5 | 0 | 4 | 1 | 0/5 |
| **All AI video** | 50 | 35 | 10 | 5 | **35/50 = 70.0%** |

Real video (n = 100): 96 "NO AI SIGNS", 2 "INCONCLUSIVE" and 2 "SUSPECTED AI" (orange), with 0 red. The false alarm rate is **2.0% (0.6–7.0%)**.

The real clips are older consumer footage (2010–2016, often low resolution) and were re-encoded to H.264. Recent phone footage was not part of this set.

## 5. Synthetic and cloned voices

### 5.1 English

**Sets**
- AI: Deepfake Audio Detection Dataset v4 (CC BY 4.0), 10 clips per generator.
- Real: 60 clips from the same dataset's recordings, plus 30 LibriSpeech clips (CC BY 4.0).

| Generator | n | Detected |
|---|---|---|
| Amazon Polly | 10 | 10/10 |
| ElevenLabs | 10 | 8/10 (1 green, 1 "No speech") |
| Hexgrad Kokoro | 10 | 10/10 |
| Hume AI | 10 | 10/10 |
| Luvvoice | 10 | 10/10 |
| Speechify | 10 | 10/10 |
| **All AI voices** | 60 | **58/60 = 96.7% (88.6–99.1%)** |

Real voices (n = 90): 88 "NO AI SIGNS", 1 "No speech" and 1 "SUSPECTED AI" (orange). The false alarm rate is **1.1% (0.2–6.0%)**, with 0 red.

### 5.2 Spanish

**Sets**
- Real: 40 Multilingual LibriSpeech Spanish clips (CC BY 4.0) from 6 speakers.
- AI: the same sentences synthesized by MMS-TTS Spanish (20 clips) and Piper es_ES and es_MX (10 clips each).

| Generator | n | Detected |
|---|---|---|
| MMS-TTS Spanish | 20 | 20/20 |
| Piper es_ES (davefx) | 10 | 10/10 |
| Piper es_MX (claude) | 10 | 10/10 |
| **All AI voices** | 40 | **40/40 = 100% (91.2–100%)**, all red |

**Real voices: 33 verdicts.** 32 "NO AI SIGNS" and 1 "No speech". The false alarm rate is **0/33 (0–10.4%)**.

**7 real clips without a verdict.** They are not counted, and none of them failed:
- 3 were refused by the staging engine's own daily capacity guard ("Today's analysis capacity has been reached").
- 4 were not sent because the run hit the compute budget approved for it.

**Limits of this set**
- Only 6 speakers.
- Read audiobook speech.
- The AI voices come from open TTS models. Commercial Spanish voice cloning (for example ElevenLabs in Spanish) was not part of this set.

## 6. Engine fault found and fixed: Photoshop resources reported as hidden data

**The fault.** Three genuine COCO photographs were marked "Suspicious" for hidden data. Each had a high-entropy Photoshop APP13 segment, which normally holds an embedded thumbnail, IPTC data and ICC data.

**The fix (engine 0.40.1).**
- APP13 is now parsed as Photoshop resource blocks (8BIM).
- Known resources are excluded from the hidden-data check.
- The check still applies to unknown resource IDs, to bytes outside valid blocks and to APP13 segments that are not Photoshop data.

**Verification.**
- 11 gate tests pass, including malicious payloads placed in an unknown resource, after the last block, and with a forged block size.
- The same 60 COCO photos were re-run after the fix:
  - "Suspicious" hidden data: from 3 to 0.
  - APP13 findings: 0.
  - All other verdicts unchanged.
- Staging live checks passed.
- Production runs 0.40.1. The first 60-minute watch was interrupted when the project's compute balance ran out and all Spaces paused. After the Spaces were resumed, a full 60-minute watch was run: health returned 0.40.1 every 5 minutes and both production Spaces stayed RUNNING.

## 7A. Engine 0.41.0 / 0.42.0: second, independent AI detector

**Detector.** wiltodelta/raiw-source-classify, v12 weights:
- Licence: Apache-2.0.
- Runtime: CPU only (ONNX), so it uses no GPU.
- Weights: pickle-free, revision pinned to f32dc1bd.
- Package: raiw-source-classify 0.13.0.

**Pre-adoption review.**
- The package has no network access beyond the pinned weights download, no pickle and no code execution.
- The detector is ranked first for zero false positives on a public 20-detector leaderboard. That leaderboard is published by the detector's own author, so ScreenVeil re-measured it independently on the files of this report.

**Fusion rule.** The new detector can raise a "no signs" or "inconclusive" result to SUSPECTED (orange). It never produces HIGH (red) and never lowers a verdict.
- **Images:** one positive is enough to raise the result.
- **Video:** at least 2 of the 8 sampled frames must be positive.

**Measurement.**
- *Offline, on CPU, on the same files as sections 3–4.* All 398 images matched the report's SHA-256 values.
  - Images: 197/238 AI detected (0.40.0: 181). The new detector alone flagged 0 of the 160 real photos.
  - Video: 38/50 AI detected (0.40.0: 35). The new detector flagged no frame at all in any of the 100 real videos.
- *Confirmed on staging after each release.*
  - 0.41.0: FLUX.2 [klein] 8/12 (was 1/12). Real photos: the same 2 alerts in 138 that 0.40.0 already gave, no new one.
  - 0.42.0: HunyuanVideo 1.5 3/5, LongCat 5/5, Kling-family 0/5, LTX-2 1/5. 0 alerts on 26 real Kinetics clips.

**Per-generator detection (images, engine 0.42.0):**

| Generators | Detected |
|---|---|
| FLUX.2 [klein] | 8/12 |
| Recraft v3 | 6/12 |
| Veo 3 stills | 10/12 |
| Wan 2.5 stills | 8/12 |
| Z-Image Turbo | 9/12 |
| GPT-image-1.5 | 11/12 |
| Midjourney 7 | 12/12 |
| Illustrious | 12/12 |
| Halfmoon | 5/5 |
| Ideogram 2.0 | 4/4 |
| Seedream 5.0 | 5/5 |
| Recraft v2 | 3/3 |
| Nano Banana Pro | 3/4 |
| Lumina | 6/6 |
| Aurora | 5/6 |
| Frames | 3/4 |
| DeepFloyd IF | 42/60 |

**Results files.**
- `eval/candidate_raiw_2026-12-18.json`
- `eval/candidate_raiw_video_2026-12-18.json`
- `eval/lab_check_v0.41.0_staging.json`
- `eval/lab_check_v0.42.0_staging.json`

**Production.** Each version ran a 60-minute production watch with automatic rollback. Both watches ended OK with no rollback; see `eval/release_v0.42.0_screenveil+screenveil-api.json`.

## 7. File-threat modules

- **Hidden instructions aimed at AI agents (v0.32.0).**
  - 28/28 gate cases correct.
  - 0 orange or red alerts on 981 clean real files.
  - Staging: hidden text in a DOCX, in HTML and in an invisible PDF layer was marked red; the clean DOCX was green.
- **QR codes blended into AI images (v0.39.0).**
  - 40 AI-made QR images (PNG and JPEG q80).
  - All 21 that a reference decoder can read were found, plus 3 it could not read.
  - 0 false alarms on 38 clean images. Median 628 ms per image.
- **Browser extensions (v0.37.0).**
  - 6/6 form/OTP-theft cases correct.
  - 24 legitimate extensions (Bitwarden, uBlock Origin, LastPass, 1Password, Grammarly, Dark Reader and others) received no new alerts.
- **Threat-intelligence rules.**
  - Each rule set ships with positive and negative tests.
  - Every health-log run reviewed for this report shows zero false positives on the negative sets.
- **API and abuse controls (v0.36.0, staging).**
  - A file with hidden instructions was BLOCKED; a clean file was ALLOWED.
  - A fake license key was refused with 401.
  - From the fifth bad key on, requests were rate-limited with 429.
- **Signed receipts.**
  - Ed25519 + ML-DSA-65 (FIPS 204).
  - NIST ACVP ML-DSA-65 known-answer vectors pass in the release gate.

## 8. Speed

These timings were measured on the shared ZeroGPU staging Space and include queueing.

| Batch | Run | Median time |
|---|---|---|
| 10 images | Run 1 | 12.6 s |
| 10 images | Run 2, busier queue | 24.1 s |
| 10 voice clips | Run 1 | 56 s |
| 2 videos | Run 2 | 12.3 s |

Dedicated GPU hardware is planned from the first sale and is not part of these figures.

## 9. Known limits and next engineering actions

**Not detected reliably (engine 0.42.0)**
- Kling-family video: 0/5.
- LTX-2: 1/5.
- Recraft v3: 6/12.
- HunyuanVideo 1.5: 3/5.
- FLUX.2 [klein]: 8/12.
- DeepFloyd IF: 42/60.

**Action:** evaluate additional open detectors on these generators. An addition ships only if it raises detection on them without raising false alarms on the 383 real files of this report.

**Not supported**
- Face swaps inside otherwise real photos or videos.
- Object removal without metadata.
- Absence of C2PA Content Credentials is not treated as evidence of anything.

**Not yet measured**
- Other languages.
- Commercial voice cloning in Spanish.
- Recent smartphone video as the real reference.
- Compressed messenger audio such as WhatsApp voice notes.

**Other limits**
- Short or silent audio can return "No speech" instead of a verdict.
- Sample sizes per generator are small, so read each per-generator figure with its interval.

## 10. Reproducibility and sources

The ScreenVeil lab bank (private) holds every run file:
- `eval/lab_media_eval_2026-12-18.json`: ELSA, COCO and English voices.
- `eval/lab_media_eval_2026-12-18b.json`: OpenFake, DeepFloyd IF and AI video.
- `eval/lab_media_eval_2026-12-18c.json`: real video.
- `eval/lab_recheck_coco_v0.40.1.json`: the post-fix re-check.
- `eval/lab_voice_es_2026-12-18.json` and `eval/lab_voice_es_real_2026-12-18.json`: Spanish voices.
- Threat-module evaluations: `qr_eval_v0.39.0`, `ext_formtheft_v0.37.0`, `live_hidden_instr_v0.32.0_staging`, `lab_api_test_v0.36.0`.

Every test file can be re-run against any later engine version.

| Dataset | Used for | Licence |
|---|---|---|
| ELSA D3 (EU ELSA project) | AI images, Stable Diffusion family and DeepFloyd IF | as published by the project |
| OpenFake (ComplexDataLab) | Current image generators and real photos | CC BY-NC 4.0 |
| COCO | Real photographs | Flickr licences per image |
| Gen_videos (Hugging Face: aslhlf) | AI video; generator labels as published | none stated |
| Kinetics-mini | Real video | YouTube source |
| MSR-VTT | Real video | as published |
| UCF101 subset | Real video | Apache-2.0 repository |
| Pexels | Real video | Pexels licence |
| Deepfake Audio Detection Dataset v4 | Voices | CC BY 4.0 |
| LibriSpeech | Real voices | CC BY 4.0 |
| Multilingual LibriSpeech Spanish | Real Spanish voices | CC BY 4.0 |
| MMS-TTS Spanish | AI Spanish voices | CC BY-NC 4.0 |
| Piper voices | AI Spanish voices | as published |

*Security delayed is security denied.*
