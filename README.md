# SPEECH-TO-SPEECH-TRANSLATION-FOR-LOW-RESOURCE-INDIC-LANGUAGE-USING-LANGUAGE-PIVOTING


A multilingual speech-to-speech translation system designed to improve communication across low-resource and underrepresented Indian languages through language pivoting and multi-path translation.

## 📌 Overview

India is home to hundreds of languages and dialects, but many of them have limited speech datasets, translation resources, and language technologies. Existing speech translation systems primarily focus on high-resource languages, leaving low-resource and tribal languages with limited support.

This project proposes a scalable speech-to-speech translation pipeline that combines:

* 🎙️ Automatic Speech Recognition (ASR)
* 🌐 Multilingual Machine Translation
* 🔄 Language Pivoting
* 🧠 Language Correction and Refinement
* 🔀 Multi-Path Translation
* 🔊 Text-to-Speech (TTS) Synthesis

The system is designed to translate spoken input from low-resource Indic languages into a target language while preserving semantic meaning and improving translation quality.

---

## 🚀 Key Features

### 🎤 Speech Recognition

The system converts speech into text using multilingual ASR models.

* Uses **Whisper Large V3**
* Supports multilingual speech recognition
* Uses proxy-based ASR for languages with limited direct model support
* Improves coverage for low-resource and tribal languages

### 🌍 Language Pivoting

When direct translation between two languages is unavailable, an intermediate high-resource language is used as a pivot.

```text
Source Language
      ↓
Intermediate Pivot Language
      ↓
Target Language
```

This approach helps overcome the lack of direct parallel datasets between many Indic language pairs.

### 🔀 Multi-Path Translation

The system generates multiple possible translation paths:

* Direct translation
* Pivot-based translation
* Translation through different proxy languages

The generated outputs are ranked using semantic similarity, and the best translation is selected.

### ✨ Language Correction and Refinement

Translated text is refined to improve:

* Grammatical correctness
* Sentence structure
* Fluency
* Semantic consistency
* Contextual accuracy

### 🔊 Speech Synthesis

The refined translated text is converted back into natural speech using a Text-to-Speech system.

The output aims to provide:

* Correct pronunciation
* Natural intonation
* Improved speech rhythm
* Intelligible target-language speech

---

## 🏗️ System Architecture

```text
┌──────────────────────┐
│   Input Speech       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Automatic Speech     │
│ Recognition (ASR)    │
│ Whisper Large V3     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Source Language Text │
└──────────┬───────────┘
           │
           ▼
┌────────────────────────────────┐
│ Multi-Path Translation         │
│                                │
│ Direct Path                    │
│ Pivot Language Path            │
│ Proxy Language Paths           │
└──────────┬─────────────────────┘
           │
           ▼
┌──────────────────────┐
│ Semantic Similarity  │
│ Based Selection      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Language Correction  │
│ and Refinement       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Text-to-Speech (TTS) │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Translated Speech    │
└──────────────────────┘
```

---

## 🧩 Technology Stack

| Component            | Technology       |
| -------------------- | ---------------- |
| Speech Recognition   | Whisper Large V3 |
| Machine Translation  | IndicTrans2      |
| Language Refinement  | NLLB-200         |
| Semantic Similarity  | LaBSE            |
| Speech Dataset       | IndicVoices      |
| Speech Synthesis     | Multilingual TTS |
| Programming Language | Python           |

---

## 📊 Dataset

The system is evaluated using multilingual Indic speech datasets, primarily:

### IndicVoices

IndicVoices provides multilingual speech data covering:

* High-resource Indian languages
* Low-resource Indian languages
* Very low-resource languages
* Tribal and underrepresented languages

Additional speech samples may be collected manually for languages with limited existing resources.

---

## 📈 Evaluation Metrics

The system evaluates translation quality using multiple metrics.

### COMET-QE

Measures the overall quality of the generated translation without requiring a reference translation.

**Higher score = Better translation quality**

### Semantic Similarity

Measures how well the translated output preserves the meaning of the original input.

**Higher score = Better meaning preservation**

### Repetition Score

Measures redundancy in generated text.

**Lower score = Better output diversity**

### Back-Translation Consistency

The translated output is translated back into the source language to verify whether the original meaning is preserved.

**Higher score = Better semantic consistency**

---

## 🎯 Problem Addressed

Many low-resource Indic languages face challenges such as:

* Limited annotated speech data
* Lack of parallel translation datasets
* Limited Text-to-Speech support
* Poor direct translation availability
* Low translation accuracy
* Semantic errors
* Unnatural speech output

This project addresses these challenges by using a flexible language-pivoting framework that enables translation even when direct language-pair resources are unavailable.

---

## 💡 Why Language Pivoting?

Direct translation is not available for every pair of Indian languages.

For example:

```text
Language A ───────X───────> Language C
   │
   ▼
Language B
   │
   ▼
Language C
```

Instead of relying only on direct translation, the system uses a high-resource intermediate language to bridge the gap.

This makes the system:

* More scalable
* More flexible
* Better suited for low-resource languages
* Capable of supporting more language pairs

---

## 🧪 Experimental Results

The proposed system is designed to improve translation quality compared to baseline systems such as:

* IndicTrans2
* Google Translate

The system demonstrates improvements particularly for:

* Low-resource languages
* Very low-resource languages
* Tribal and underrepresented languages

The use of language pivoting and multi-path translation helps improve semantic preservation and translation accuracy.

---

## 🔮 Future Work

Future improvements include:

* ⚡ Real-time speech-to-speech translation
* 📱 Deployment on mobile and edge devices
* 🌐 Support for additional low-resource and tribal languages
* 🚀 Reduced computational cost and latency
* 🎙️ Improved speech synthesis quality
* 🔁 End-to-end multilingual speech translation
* 🧠 Improved automatic pivot-language selection

---

## 📚 References

1. Gala et al., *IndicTrans2: Towards High-Quality and Accessible Machine Translation Models for all 22 Scheduled Indian Languages*, TMLR, 2023.
2. Doddapaneni et al., *IndicGenBench: A Multilingual Benchmark to Evaluate Generation Capabilities of LLMs on Indic Languages*, 2024.
3. Pakray et al., *Findings of the WMT 2024 Shared Task on Low-Resource Indic Language Translation*, 2024.
4. Das et al., *IWSLT 2025 Indic Track System Description Paper*, 2025.
5. Javed et al., *IndicVoices: Towards Building an Inclusive Multilingual Speech Dataset for Indian Languages*, 2024.
6. Chadha et al., *Vakyansh: ASR Toolkit for Low Resource Indic Languages*, 2022.

---

## ⭐ Project Goal

> **To enable inclusive and accurate speech communication across India's diverse linguistic landscape by bringing speech translation technology to low-resource and underrepresented Indic languages.**

---
