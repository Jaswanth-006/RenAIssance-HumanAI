# RenAIssance - HumanAI
RenAIssance Project Tests for Prospective GSoC 2026 Applicants

## Tasks & Results

### Test I: Optical Character Recognition of Printed Sources

- **Objective:** Build a complete end-to-end OCR pipeline capable of reading 17th-century Spanish printed manuscripts, from raw PDF scans all the way to linguistically corrected text output.
- **What I Did:**
  - Designed a three-stage architecture combining  computer vision, a custom deep learning model, and a late-stage NLP correction layer to handle the unique degradations found in historical documents.
  - Used two datasets of 17th-century Spanish books (*Nobleza Virtuosa* and *Noble Perfecto* by Padilla), each consisting of a PDF scan paired with a DOCX ground-truth transcription.

#### Stage 1 - Data Preprocessing:
- Converted each PDF page into images and split dual-column pages into individual single-column images.
- Ran CRAFT word detection on each page to extract bounding box coordinates for every word region.
- Sorted bounding boxes spatially (top-to-bottom, left-to-right) and aligned them with ground-truth word counts using a sliding-window offset algorithm to correct for header/footer noise.
- Aligned ground-truth transcriptions from the DOCX files line-by-line to the detected bounding boxes, dynamically merging or splitting boxes where over- or under-segmentation occurred.
- Cropped each aligned word region and applied a restoration pipeline: upscaling, noise removal, binarization, deskewing, morphological closing, and border cropping.
- Padded and resized every word crop to a fixed 200×40 px canvas, saved spatial metadata (page, line, word, X/Y coordinates) to CSV, and generated augmented variants to expand the training set 3 times.

#### Stage 2 - OCR Model:
- Built a Dilated ResNet-CRNN: two standard residual stages followed by a dilated residual stage to expand the receptive field without destroying spatial resolution, then fed into two stacked Bidirectional LSTM layers.
- Replaced standard CTC loss with a custom Focal CTC Loss (γ = 2.0) to force the model to focus on degraded and ambiguous historical glyphs.
- Trained with dynamic learning rate reduction and early stopping , restoring best weights automatically.
- At inference used CTC Beam Search (top-3 paths) to produce three alternative character hypotheses per word.
- Applied a Deterministic Lexicon Decoder with a 17th-century orthographic substitution matrix (s↔f, u↔v, i↔j) — words resolved here were accepted immediately; failures were logged as residual errors for Stage 3.

#### Stage 3 - LLM Correction:
- Loaded a Spanish BERT Masked Language Model as the late stage corrector, chosen over a generative LLM to avoid hallucination of historically plausible but incorrect words.
- For each residual error, used the saved spatial metadata to reconstruct the surrounding sentence in true reading order (top-to-bottom, left-to-right), replacing the failed word with a `[MASK]` token.
- Queried BERT for its top-15 grammatically probable predictions for the masked slot, then intersected these with the CRNN's top-3 beam hypotheses  if any optical guess matched a BERT prediction, that word was accepted as the final output.
- Words with no intersection fell back to the primary beam hypothesis, preventing hallucination of text not observed optically.

#### Outcome:

| Metric | Result |
|---|---|
| Word Accuracy | **93.28%** |
| Character Error Rate (CER) | **1.88%** |
| MLM Recovery Rate | **12.5%** of residual errors recovered by BERT |

The late-stage BERT integration successfully recovered a measurable subset of errors that the CRNN and lexicon decoder alone could not resolve, demonstrating the value of intersecting optical and grammatical probability spaces for historical OCR correction.

---

### Test II: Text Recognition of Handwritten Sources

- **Objective:** Build a multi-stage OCR pipeline using a Vision-Language Model (VLM) as the core reasoning engine at every stage from image understanding and region detection, through transcription, to orthographic correction evaluated against ground truth transcriptions of an 18th-century Basque-Spanish handwritten manuscript (*AHPG-GPAH 1:1716, A.35 – 1744*) given in the test link.

- **What I Did:**
  - Implemented three independent end-to-end pipelines to systematically compare how different segmentation strategies affect VLM transcription quality.
  - Used **Qwen2.5-VL-3B-Instruct** (without finetuning) as the core VLM across all pipelines for transcription, and **Flan-T5-Large** as the LLM correction stage in all pipelines.
  - Evaluated all pipelines using **jiwer** against the ground truth, reporting WER, CER, and a full substitution/deletion/insertion breakdown.

#### Pipeline A - CRAFT-Based Region Detection & Sequential Transcription
- **Stage 1 (Physics-Based Preprocessing & CRAFT Text Detection):** Loaded manuscript images, converted to grayscale, and applied adaptive Gaussian binarization to separate ink from background under uneven illumination. Performed morphological opening and dilation for noise removal and stroke recovery, then converted to RGB and rendered diagnostic visualizations. Ran CRAFT via the EasyOCR backend to generate character-affinity heatmaps, clustered into bounding boxes using DBSCAN. Selected the top 20 highest-confidence regions, sorted by vertical position to approximate reading order.
- **Stage 2 (Qwen2.5-VL Transcription):** Passed each cropped region individually to Qwen2.5-VL-3B-Instruct with a structured prompt to transcribe the handwriting.
- **Stage 3 (Flan-T5 Orthographic Correction & Evaluation):** Concatenated the 20 VLM outputs and passed them to Flan-T5-Large to normalize early modern Spanish spelling conventions.
- **Result →** WER: 91.52% | CER: 73.32% 

#### Pipeline B - Florence-2 + SAM Geometric Layout Parsing & Masked Transcription
- **Stage 1 (Florence-2 Macro Layout Detection & SAM Micro-Mask Generation):** Loaded Florence-2 in dense region captioning mode to detect 34 macro-level layout regions across the full manuscript page. Passed these boxes as spatial prompts to the Segment Anything Model (SAM), which generated pixel-accurate binary masks for each region. Both models were sequentially evicted from VRAM after use.
- **Stage 2 (Qwen2.5-VL Transcription on Masked Regions):** Passed each of the 34 SAM-masked image crops individually to Qwen2.5-VL-3B-Instruct. Concatenated all 34 outputs in spatial order.
- **Stage 3 (Flan-T5 Correction & Evaluation):** Applied the same Flan-T5 orthographic correction and evaluation.
- **Result →** WER: 83.02% | CER: 55.01% 

#### Pipeline C - Full-Page Native Inference with XML Spatial Structuring
- **Stage 1 (Data Ingestion & Ground Truth Preparation):** Loaded the full-resolution manuscript JPEG with no preprocessing, cropping, or region detection. Parsed the ground truth DOCX programmatically to isolate the raw historical Spanish text, stripping English editorial notes.
- **Stage 2 (Full-Page VLM Inference with XML Spatial Tagging):** Passed the entire manuscript page as a single image to Qwen2.5-VL-3B-Instruct. Prompted the model to transcribe all visible text and structure its output using XML spatial tags (`<main_text>` and `<marginalia>`), enabling coherent, full-context reasoning across the complete page in one inference call. Parsed the model output to extract only the `<main_text>` block for evaluation.
- **Stage 3 (Flan-T5 Correction & Final Evaluation):** Segmented the extracted main text into logical chunks and applied Flan-T5 correction sequentially.
- **Result →** WER: 61.79% | CER: 22.76% 

#### Outcome

| Pipeline Architecture | Detection Method | Regions | WER | CER |
|---|---|---|---|---|
| **Pipeline A** | CRAFT | 20 | 91.52% | 73.32% |
| **Pipeline B** | Florence-2 + SAM | 34 | 83.02% | 55.01% |
| **Pipeline C** | Full-Page | 1 | **61.79%** | **22.76%** |

### Evaluation Metrics

To  assess transcription quality across the pipelines, performance was quantified using sequence-level distance metrics:

* **Character Error Rate (CER):** The primary metric for morphological precision. CER calculates the minimum number of character-level edits (insertions, deletions, substitutions) required to match the ground truth, normalized by the total number of target characters. It is crucial for historical OCR because it accurately scores partial successes on archaic abbreviations, ligatures, and interchangeable characters (e.g., u/v, s/f) without penalizing the entire word.
* **Word Error Rate (WER):** Measures full semantic and structural accuracy by calculating the minimum number of word-level edits needed to match the ground truth. While stricter than CER, WER provides a realistic measure of the text's downstream usability for historians and researchers, capturing broader layout failures (deletions) and model hallucinations (insertions/substitutions).

