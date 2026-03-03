# 📝 SHL Hybrid Grammar Scoring Engine

A **Hybrid AI-Powered Grammar Scoring Engine** that evaluates spoken responses by combining acoustic, semantic, and deep speech representations.

This system integrates multiple AI models to capture pronunciation quality, fluency, and grammatical accuracy, achieving strong correlation with human-evaluated grammar scores.

---

## 🚀 Project Overview

This project implements a **multi-modal grammar scoring pipeline**:

1. 🎙 Speech-to-text transcription  
2. 🎧 Acoustic feature extraction  
3. 🧠 Semantic embedding generation  
4. 🔊 Deep speech representation modeling  
5. 📊 Ensemble learning with XGBoost  

By combining audio-level and linguistic-level signals, the model captures both pronunciation quality and grammatical structure.

---

## 🧠 Architecture

### Step 1: Speech Transcription
- OpenAI Whisper model converts spoken audio into text.

### Step 2: Feature Extraction

Three parallel feature pipelines are used:

#### 🔹 Acoustic Features (librosa)
- MFCCs
- Spectral Centroid
- Spectral Bandwidth
- Zero Crossing Rate
- Chroma Features

#### 🔹 Semantic Embeddings (SentenceTransformer)
- Dense contextual text embeddings
- Captures grammar structure and semantic coherence

#### 🔹 Deep Speech Representation (wav2vec2)
- Facebook wav2vec2 pretrained model
- Extracts high-level speech representations

Total features generated: **500+**

---

## 🤖 Model Training

- All extracted features are concatenated
- Trained using **XGBoost**
- Evaluated using **5-Fold Cross Validation**
- Optimized for correlation with human grammar scores

This hybrid ensemble approach improves robustness compared to single-modality systems.

---

## 📊 Why This Approach Works

Traditional grammar scoring focuses only on text.

This system captures:

- Pronunciation quality
- Speech fluency
- Acoustic clarity
- Semantic structure
- Grammatical coherence

The fusion of audio and linguistic signals enables more human-like evaluation.

---

## 🛠 Tech Stack

- Python
- OpenAI Whisper
- librosa
- SentenceTransformers
- Facebook wav2vec2
- XGBoost
- Scikit-learn
- NumPy
- Pandas

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/uniyalmanas/SHL-Grammar-Scoring-Engine.git
cd SHL-Grammar-Scoring-Engine
