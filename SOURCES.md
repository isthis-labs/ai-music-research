# Sources by study

The corpus uses [AI Music Deduplicated](https://huggingface.co/datasets/ai-music/ai-music-deduplicated), [Free Music Archive](https://huggingface.co/datasets/benjamin-paine/free-music-archive-commercial-16khz-full) and [SoundSafari](https://huggingface.co/datasets/SoundSafari/Public-Domain-Music). These links identify source collections. We do not distribute third-party recordings. Source labels describe the collections and may lack independent production records.

## 01 · Clustering of flags in the Free Music Archive

- [FMA study](https://arxiv.org/abs/1612.01840)
- [FMA subset](https://huggingface.co/datasets/benjamin-paine/free-music-archive-commercial-16khz-full)

## 02 · Human singing over generated backing tracks

- [vocadito](https://zenodo.org/records/5557945)
- [CC0 Music](https://huggingface.co/datasets/mrfakename/cc0-music-captioned)
- [Udio clips](https://huggingface.co/datasets/mrfakename/udio-30s)
- [Suno dataset](https://huggingface.co/datasets/Kukedlc/suno-ai-music-dataset)
- [VocalSet](https://zenodo.org/records/1442513)
- [Singing Voice 1K](https://huggingface.co/datasets/laion/singing-voice-1k)

## 03 · Detection across five excerpt lengths

- [AI Music Deduplicated](https://huggingface.co/datasets/ai-music/ai-music-deduplicated)
- [FMA subset](https://huggingface.co/datasets/benjamin-paine/free-music-archive-commercial-16khz-full)
- [SoundSafari](https://huggingface.co/datasets/SoundSafari/Public-Domain-Music)

## 04 · A paired comparison on ACE Music recordings

- [ACE Music v1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
- [ACE Music Flash corpus](https://huggingface.co/datasets/scragnog/ace-music-flash-minted-corpus)
- [FMA subset](https://huggingface.co/datasets/benjamin-paine/free-music-archive-commercial-16khz-full)

The reserved sample came from the scragnog corpus. The wider comparison also used public examples from [audio-cpp](https://huggingface.co/audio-cpp/ACE-Music-V1-Flash-GGUF), [HoppouAI](https://huggingface.co/HoppouAI/ACE-Music-v1-Flash-LM-HoppouAI-LoRA), [WaveCut](https://huggingface.co/WaveCut/ACE-Music-V1-Flash-OrbitQuant-W4A8), [Moear](https://huggingface.co/Moear/ACE-Music-V1-Flash-Ascend), [gguf-org](https://huggingface.co/gguf-org/ace-music-v1-flash-gguf) and [supermind](https://huggingface.co/supermind/ACE-Music-V1-Flash-BF16-comfyui).

## 05 · Can vocal separation recover evidence of an AI backing track?

[Study 05, Table 3](https://isthissong.ai/research/ai-backing-tracks#table-3) reports the two vocal pairings at the quieter backing level. Both pairings use the same 64 instrumentals. We ran the two tests separately for each recording.

- [Music Arena](https://huggingface.co/datasets/music-arena/music-arena-dataset) supplied the 64 instrumentals labeled Sonauto.
- [VocalSet](https://doi.org/10.5281/zenodo.1442513) supplied 20 vocal takes and [vocadito](https://doi.org/10.5281/zenodo.5557945) supplied 19. Some takes were reused.
- The [study methods](https://isthissong.ai/research/ai-backing-tracks#recordings) describe Treblo’s platform check and its coverage at the time of testing.

## 06 · A blind test of AI music detection on 10-second clips

[Study 06, Table 1](https://isthissong.ai/research/ai-music-detection-10-second-clips#primary) reports the original 10-second excerpts in the final blind round. The source counts below include the two recordings that yielded no score. The table includes only scored clips.

- [Music Arena](https://huggingface.co/datasets/music-arena/music-arena-dataset) supplied 199 generated recordings, including one that yielded no score.
- [Music AI Human Test Audio](https://huggingface.co/datasets/EZMONYI/music-ai-human-test-audio) supplied 30 generated recordings.
- [ACE Music v1 Flash corpus](https://huggingface.co/datasets/scragnog/ace-music-flash-minted-corpus) supplied six generated recordings. Study 04 used different files from this collection.
- We used [MTG-Jamendo metadata](https://github.com/MTG/mtg-jamendo-dataset) to select 396 archival recordings released from 2005 through 2017, one per credited artist. One yielded no score.
