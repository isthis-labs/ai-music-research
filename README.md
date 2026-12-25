# AI music detection studies

**IsThisSong.ai · Aggregate tables for six studies**

The [first four studies](https://isthissong.ai/research) examined historical recordings, human vocals over generated backing tracks, excerpt length and detector updates. Two follow-ups tested [vocal separation](https://isthissong.ai/research/ai-backing-tracks) and [detection on 10-second clips](https://isthissong.ai/research/ai-music-detection-10-second-clips).

## Original collection · 15 December 2026

[IsThisSong.ai](https://isthissong.ai/research) analyzed **51,717 recordings** from six sources. The table below shows the **16,362 recordings** originally set aside for evaluation. The evaluation set is included in the full collection. The counts describe archived detector versions and cannot establish the accuracy of the current service.

## Evaluation subset · v139

| Source | Tracks | Strong | Review | Weak |
| --- | ---: | ---: | ---: | ---: |
| Suno | 4,702 | 4,689 | 5 | 8 |
| Udio | 5,330 | 5,238 | 83 | 9 |
| Mureka | 1,708 | 1,708 | 0 | 0 |
| Sonauto | 2,027 | 1,985 | 1 | 41 |
| Free Music Archive | 2,202 | 14 | 50 | 2,138 |
| SoundSafari | 393 | 0 | 1 | 392 |
| **Total** | **16,362** | **13,634** | **140** | **2,588** |

The share flagged was similar for Udio (98.27%) and Sonauto (97.93%). Among the 92 Udio tracks without a strong flag, 83 went to review. Among the 42 Sonauto tracks without a strong flag, 41 had weak signals. The platform labels come from the collections. The analysis is retrospective.

## Data files

| Study | What you can check | Download |
| --- | --- | --- |
| Corpus · v139 | Counts from six sources for all 51,717 recordings and both subsets | [Full sample and subsets](data/00-corpus.csv) |
| [01 · Historical recordings](https://isthissong.ai/research#historical-recordings) | How many recording groups contained a flag | [Archive groups](data/01-archive.csv) |
| [02 · Human singing and generated backing](https://isthissong.ai/research#human-vocals) | Which mixes changed when the vocal stayed fixed | [Paired counts](data/02-pairs.csv) · [Mixes](data/02-mixtures.csv) |
| [03 · Excerpt length](https://isthissong.ai/research#excerpt-length) | How the same recordings changed across five durations | [Durations](data/03-duration.csv) · [Paired changes](data/03-paired-change.csv) |
| [04 · ACE Music v1 Flash](https://isthissong.ai/research#version-comparison) | How preparation and detector updates affected separate comparisons | [Preparation](data/04-preparation.csv) · [Versions](data/04-versions.csv) |
| [05 · Human vocals and AI backing tracks](https://isthissong.ai/research/ai-backing-tracks) | Which signals disappeared in a mix and returned after vocal separation | [Recovery counts](data/05-vocal-separation.csv) |
| [06 · Detection on 10-second clips](https://isthissong.ai/research/ai-music-detection-10-second-clips) | How often each detector version flagged the same openings | [Paired sample counts](data/06-10-second-clips.csv) |

For IsThisSong.ai, only a **strong** signal counts as a flag. The other two categories are **review** and **weak**. A flag describes the sound in the excerpt. It does not identify the songwriter or the singer. For flag rates, the denominator includes all three scored categories. Study 05 also reports a separate platform test.

## Reading the tables

### Corpus · v139

We started with 56,934 files. Screening removed 46 unusable files, 4,472 duplicates or related items and 699 early development examples. We analyzed up to the first five minutes of each of the remaining 51,717 recordings, totaling 2,381.1 hours.

In [the corpus table](data/00-corpus.csv), full equals evaluation plus remainder. The 16,362 evaluation recordings share no recorded group identifiers with the 35,355 remaining recordings, which include development material. Earlier results informed later decisions. The evaluation is retrospective. Strong percent is 100 × strong / recordings, rounded to two decimals. For the evaluation rows labeled Suno, Udio, Mureka and Sonauto, summing the strong column gives 13,620 out of 13,767 recordings (98.93%). That is the share flagged in this sample. No single accuracy figure applies across all six sources.

The four platform names follow the dataset labels. Of the 51,717 recordings, 6,111 carried a continuation or external input marker, including 1,910 in the evaluation set. We retained those recordings. FMA provides historical controls. SoundSafari lacks verified production histories. The ACE Music sample in Study 04 was collected separately.

### 01 · Historical recordings · v139

The study drew 2,202 historical controls from a 16,362-recording evaluation set within a 51,717-recording research collection. A group uses a creator identifier where available or another source identifier. The second row excludes the six largest groups by size. The two rows overlap.

The expected group count holds the number of flags and group sizes fixed and assigns flags uniformly without replacement. For a group of size *n* among *N* recordings with *k* flags, the chance of at least one flag is 1 − C(*N* − *n*, *k*) / C(*N*, *k*). Summing over groups gives the expectation. Giving each group equal weight yields a mean of 0.12%. The public table omits individual group sizes, so the expectation and equal-weight estimate cannot be recomputed from that table alone. The analysis was retrospective, and production histories were incomplete.

### 02 · Vocal mixtures · v138

The first three rows in [the mixture table](data/02-mixtures.csv) use the same 38 human vocal excerpts. Each mix used a 12-second excerpt with matched root mean square levels. A value of 1 in [the paired table](data/02-pairs.csv) means a strong flag, and 0 combines review and weak. Add the two rows where the flags differ to count changed outcomes.

The initial examples informed development. The fourth row uses new Suno backing tracks and previously tested vocals. The last two rows track the same 96 synthetic voices from one system, first in isolation and then with conventional backing. These constructed mixtures cannot identify who performed a commercial recording.

### 03 · Excerpt length · v139

Each duration column counts strong flags on the same recordings, starting at the beginning of each track. FMA means Free Music Archive. SoundSafari lacks verified production histories. The panel reuses material from the evaluation set in Study 01.

In [the paired comparison](data/03-paired-change.csv), both and neither refer to strong flags at the two endpoints. Divide added minus lost by the sum of the four cells and multiply by 100 to obtain the change in percentage points. The 95% interval comes from 5,000 resamples of whole source groups. The endpoints were selected after inspection. The public tables omit group-level resampling inputs. Separate editing tests showed substantial losses under some conditions.

### 04 · ACE Music v1 Flash · v139 and v140

[Preparation](data/04-preparation.csv) cross-tabulates v139 outcomes on the same 283 files under two audio preparation procedures. The reserved rows describe a subset of the full rows. Within each sample, sum the off-diagonal counts for changes of any kind. Count only movements into or out of strong for changes in flag status.

[Versions](data/04-versions.csv) holds preparation constant and compares up to the first 60 seconds of 48 reserved recordings from the 283. They came from the same publisher and production process as the development set. Five of the 48 files changed category between the two preparation procedures on v139. An additional control check found no new flags across 7,276 distinct inputs. This comparison does not count pre-existing errors.

### 05 · Vocal separation · v159 · 18 December 2026

[Table 3](https://isthissong.ai/research/ai-backing-tracks#table-3) follows the same 64 Sonauto instrumentals through two mixes. We changed the vocal take for each instrumental and kept the backing quieter than the voice. Of the 64 original openings, 32 drew a strong signal from IsThisSong.ai and 63 produced a definite match to Treblo’s platform. Each test follows its own set of initial positives.

- `lost_on_mixing` counts original positives that disappeared when we added the voice.
- `recovered` counts how many of those lost positives returned on the extracted backing.
- `further_losses` counts original positives that survived mixing and disappeared after separation.

IsThisSong.ai recovered 7 of 21 lost signals with the first vocal pairing and 2 of 19 with the second. The two groups overlapped. In a follow-up analysis of the 18 instrumentals that lost a signal in both mixes, 6 signals returned with the first pairing and 1 with the second.

### 06 · Detection on 10-second clips · v167 and v168 · 20 December 2026

[Table 1](https://isthissong.ai/research/ai-music-detection-10-second-clips#primary) compares both versions on the first 10 seconds of each recording. Of 631 recordings, one generated clip and one archival clip yielded no score. The CSV reports the remaining 234 generated clips and 395 archival clips.

On the generated clips, v168 kept all 19 flags from v167 and added 189. Both versions flagged the same two archival clips. We treat these as possible false alarms because the release dates alone cannot establish how the recordings were made.

We selected generators that earlier tests rarely covered or often missed. Only 26 of the 234 generated clips carried one of the four platform labels in the v139 evaluation. That evaluation used up to five minutes per recording. Differences in both the music and the excerpt length prevent a direct comparison of the two rates.

## Study 08 · Same-dataset cross-detector benchmark · 25 December 2026

[Study 08](https://isthissong.ai/research/cross-detector-benchmark) evaluates IsThisSong.ai alongside four pinned open-source baselines on the exact same audio files: **AI-Music-Detection AST-60s** (`AI-Music-Detection/ai_music_detection_large_60s`, 90.8M params), **SONICS SpecTTTra α-120s** (`awsaf49/sonics-spectttra-alpha-120s`, 18.7M params), **SONICS SpecTTTra β-5s** (`awsaf49/sonics-spectttra-beta-5s`, 18.7M params), and **Deezer ISMIR 2025 Fakeprint LR** (`lofcz/ai-music-detector`, 3.6K params).

- **Panel A (100 balanced tracks × 6 post-production conditions = 600 runs + 100 full-length fairness check)**: 50 AI tracks (15 Suno, 15 Udio, 10 Mureka, 10 Sonauto) and 50 human tracks (15 studio masters, 10 FMA, 15 Vocadito solo voice, 10 VocalSet solo voice). On clean baseline files (`00_baseline`), F1 / TPR / FPR were: IsThisSong.ai v171 **1.000** (100% / 0%), AST-60s **0.940** (94% / 6%), SpecTTTra β-5s **0.650** (52% / 8%), SpecTTTra α-120s tiled **0.635** (66% / 42%), and Deezer ISMIR LR **0.471** (32% / 4%). After full studio mastering + MP3 (`09_full_studio_mp3`), IsThisSong.ai held **0.990** (98% / 0%) while AST-60s moved to **0.863** (88% / 16%) and Deezer LR dropped to **0.333** (20% / 0%). Under extreme lossy AAC (`10_extreme_chain_aac`) and 1.5% tape varispeed (`11_tape_varispeed_1_5pct`), all tested detectors degraded (IsThisSong.ai TPR dropped to 44% and 66% respectively, at 0% human FPR).
- **Panel B (strictly blind 27-generator unseen-model & archival cohort, n = 979 PCM + 979 AAC = 1,958 clips)**: 371 AI clips across 27 generators (including ElevenLabs Music v1, Lyria 3, Magenta RT, ACE-Step 1.5, Riffusion Fuzz, Sonauto, Stable Audio, MusicGen, HeartMuLa, YuE2) and 608 archival human clips (254 FMA, 354 Jamendo). On 10-second PCM clips, F1 / TPR / FPR were: IsThisSong.ai v168 **0.973** (96.0% / 0.8%), SpecTTTra α-120s tiled **0.394** (33.7% / 22.9%), SpecTTTra β-5s **0.252** (16.2% / 7.4%), and Deezer ISMIR LR **0.215** (12.4% / 1.8%). All 15 blind AI misses by IsThisSong.ai occurred on Google Magenta RT and Google Lyria 3.

## Sources and citation

See [source collections](SOURCES.md) and [BibTeX entries](CITATION.bib). Cite the individual study and the repository revision you used. The eight CSV files for the original collection and Studies 01–04 are unchanged from [aggregate tables, edition 1](https://github.com/isthis-labs/ai-music-research/tree/eb5a95f7f028d0c7a701583dc37df0686d77a147).

## Disclosure and scope

IsThisSong.ai evaluated its own commercial product. AI assisted with analysis and writing. The studies have not undergone peer review. Some samples overlap and some informed development. Combining the denominators would double count material.

This release contains aggregate counts only. Audio files, individual results and detector code are excluded. The [public command-line project](https://github.com/isthis-labs/ai-music-fakeprint-cli) covers an earlier baseline and cannot reproduce the full studies.

No open-content license is attached to these briefs or tables. The linked collections have their own terms. For questions, corrections or permission requests, contact [IsThisSong.ai](mailto:contact@isthissong.ai).
