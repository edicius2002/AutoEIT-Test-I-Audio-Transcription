# AutoEIT Test I – Audio Transcription

## Overview

This project implements an audio-to-text transcription pipeline for Spanish Elicited Imitation Task (EIT) data as part of the AutoEIT GSoC 2026 evaluation.

The objective is to generate accurate transcriptions of participant speech while preserving disfluencies and reflecting the exact production, without correcting grammatical or lexical errors.

---

## Initial Exploration

At the beginning of the project, one of the main challenges was understanding how to effectively use the provided dataset, particularly how to segment continuous audio recordings into individual sentence-level utterances.

This led to the first working hypothesis:

> Sentence boundaries can be approximated by detecting the presence or absence of speech.

---

## Approach

### 1. Voice Activity Detection (VAD)

To test this hypothesis, a Voice Activity Detection (VAD) approach was implemented using Silero VAD.

- Audio was segmented into speech and non-speech regions
- These segments served as initial candidates for sentence-level units

---

### 2. Handling Noise and External Speakers

A key challenge in the dataset was the presence of third-party voices and background noise.

To address this:

- Segment-level volume (energy) analysis was performed
- Low-energy or inconsistent segments were filtered out
- This helped prioritize the main speaker over background or external voices

---

### 3. Segment Refinement

Several refinements were applied:

#### a. Pre-roll Padding
- A temporal buffer ("pre-roll") was added before each segment
- This preserved acoustic context and improved transcription quality

#### b. Length Filtering
- Segments that were too short or too long were removed

#### c. Segment Merging
- Segments separated by very short pauses were merged
- This avoided splitting single sentences incorrectly

---

### 4. Sentence-Level Processing

Once segmentation was completed, the task became significantly more manageable:

- Each audio file was reduced to **30 sentence-level segments**
- This provided a clear structure for transcription and evaluation

---

### 5. Automatic Speech Recognition (ASR)

A hybrid ASR strategy was implemented:

#### Models Used

- **Wav2Vec2 (wav2vec2-large-xlsr-53-spanish)**
  - Used for more "mechanical" transcription
  - Captures raw phonetic structure
  - Does not provide word-level timestamps

- **Whisper (medium)**
  - Used to obtain word-level timestamps
  - Enables detection of pauses and timing structure

#### Key Insight

Using open-source models was intentional:

- They produce less "refined" outputs than commercial systems
- This is beneficial for this task, as it preserves learner errors and disfluencies
- Avoids over-normalization of speech

---

### 6. Alignment and Temporal Reconstruction

Since Wav2Vec2 does not provide timestamps:

- Whisper outputs were used to approximate timing
- Words were aligned between both models
- Temporal structure (pauses, spacing) was reconstructed from Whisper

---

### 7. LLM-Based Enrichment and Annotation

The final transcription step uses an LLM with a controlled prompt based on the evaluation rubric.

The system performs:

- Detection of phonetic or malformed words using `/word/`
- Identification of repetitions `[rep]` and stutters `[cut]`
- Detection of unintelligible tokens `[gibberish]` under strict conditions
- Preservation and interpretation of pauses using `[pause]`

---

### 8. Controlled Processing Constraints

Strict rules are enforced during post-processing:

- No grammatical corrections are introduced
- No new words are added (except rare phonetic reconstruction cases)
- All original tokens are preserved unless explicitly removed
- Original structure (including pauses) is maintained

Additional processing includes:

- Removal of non-meaningful noise tokens under strict criteria
- Context-aware validation of incorrect words
- Limited phonetic reconstruction when multiple tokens form a valid word

---

### 9. Final Output

The final output is a fully annotated transcription that includes:

- Phonetic deviations (`/word/`)
- Repetitions (`[rep]`)
- Cuts (`[cut]`)
- Pauses (`[pause]`)
- Unintelligible segments (`[gibberish]`)

All annotations are applied while preserving the original structure and meaning.

---

## Output Format

The results are provided in:

- `AutoEIT_Test_I_Transcriptions.xlsx`

Each entry includes:

- Sentence ID
- Target sentence (stimulus)
- Transcription reflecting exact learner production

Each participant file contains **30 transcribed sentences**, as required.

---

## Challenges

- Understanding how to segment continuous audio into sentences
- Background noise and external speakers
- Imperfect segmentation from VAD
- Lack of timestamps in Wav2Vec2
- Aligning outputs from different ASR models
- Preserving disfluencies without introducing corrections

---

## Evaluation

Transcription quality was evaluated using:

- Cross-model consistency (Wav2Vec2 vs Whisper)
- Manual inspection of selected segments
- Verification of correct segmentation into 30 sentences
- Validation that disfluencies and pauses were preserved

---

## How to Run

1. Clone the repository:

- git clone https://github.com/edicius2002/AutoEIT-Test-I-Audio-Transcription.git
- cd AutoEIT-Test-I-Audio-Transcription

2. Install dependencies:

- pip install -r requirements.txt

3. Environment requirements:

- This project requires:
  - a Hugging Face token (for Wav2Vec2)
  - an OpenAI API key (for LLM-based annotation)

- Make sure these credentials are available in your environment before running the notebook.

4. Prepare input data:

- Place the audio file(s) inside the project directory (e.g., in a folder named `data/`)
- Update the file path in the notebook if necessary
- Ensure the filename matches the one referenced in the notebook

Example:
- data/sample_audio.wav

5. Run the notebook:

- Open the notebook in Jupyter or Google Colab:
  - AutoEIT_Test_I_Transcription.ipynb

- Execute all cells to reproduce the full pipeline:
  - Audio segmentation (VAD)
  - ASR transcription (Wav2Vec2 + Whisper)
  - Alignment between models
  - LLM-based enrichment and annotation
  - Final annotated transcription generation