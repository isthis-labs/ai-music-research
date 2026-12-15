# AI music detection studies

**IsThisSong.ai · 15 December 2026 · Aggregate tables, edition 1**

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

Read the [four research briefs](https://isthissong.ai/research) for methods, results and limitations.

## Data files

| Study | What you can check | Download |
| --- | --- | --- |
| Corpus · v139 | Counts from six sources for all 51,717 recordings and both subsets | [Full sample and subsets](data/00-corpus.csv) |
| [01 · Historical recordings](https://isthissong.ai/research#historical-recordings) | How many recording groups contained a flag | [Archive groups](data/01-archive.csv) |
| [02 · Human singing and generated backing](https://isthissong.ai/research#human-vocals) | Which mixes changed when the vocal stayed fixed | [Paired counts](data/02-pairs.csv) · [Mixes](data/02-mixtures.csv) |
| [03 · Excerpt length](https://isthissong.ai/research#excerpt-length) | How the same recordings changed across five durations | [Durations](data/03-duration.csv) · [Paired changes](data/03-paired-change.csv) |
| [04 · ACE Music v1 Flash](https://isthissong.ai/research#version-comparison) | How preparation and detector updates affected separate comparisons | [Preparation](data/04-preparation.csv) · [Versions](data/04-versions.csv) |

A **strong flag** is the highest of three signal categories. The others are **review** and **weak**. A flag describes the sound in the excerpt. It does not identify the songwriter or the singer. All three categories count toward the denominator.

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

## Sources and citation

See [source collections](SOURCES.md) and [BibTeX entries](CITATION.bib). Cite the individual study and this table edition. For example, IsThisSong.ai (2026). *Human singing over generated backing tracks*. Research brief 2026-02, 15 December 2026. Aggregate tables, edition 1.

## Disclosure and scope

IsThisSong.ai evaluated its own commercial product. AI assisted with analysis and writing. The studies have not undergone peer review. Some samples overlap and some informed development. Combining the denominators would double count material.

This release contains aggregate counts only. Audio files, individual results and detector code are excluded. The [public command-line project](https://github.com/isthis-labs/ai-music-fakeprint-cli) covers an earlier baseline and cannot reproduce the full studies.

No open-content license is attached to these briefs or tables. The linked collections have their own terms. For questions, corrections or permission requests, contact [IsThisSong.ai](mailto:contact@isthissong.ai).
