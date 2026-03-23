# 🖼️ Image Caption Generator

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/TensorFlow-2.13-orange?style=for-the-badge&logo=tensorflow" />
  <img src="https://img.shields.io/badge/Deep%20Learning-CNN%20%2B%20LSTM-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/NLP-Caption%20Generation-purple?style=for-the-badge" />
</p>

<p align="center">
  <b>A KKR GenAI Innovations Project</b><br/>
  <a href="https://kkrgenaiinnovations.com/">🌐 Website</a> •
  <a href="https://x.com/kkr_genai_">🐦 Twitter/X</a> •
  <a href="https://www.facebook.com/kkrgenaiinnovations">📘 Facebook</a> •
  <a href="https://www.instagram.com/kkrgenaiinnovations/">📸 Instagram</a> •
  <a href="https://www.linkedin.com/company/kkr-genai-innovations/about/">💼 LinkedIn</a> •
  <a href="https://wa.me/14708616312">💬 WhatsApp</a>
</p>

---

## 📌 Project Overview

The **Image Caption Generator** is an AI-powered project that automatically generates descriptive captions for images using **Deep Learning**. It combines:

- **Convolutional Neural Networks (CNN)** — to extract visual features from images
- **Long Short-Term Memory (LSTM)** — to generate natural language descriptions

This project is designed for students who want to explore the intersection of **Computer Vision** and **Natural Language Processing (NLP)**.

---

## 🎯 What You Will Learn

| Skill | Description |
|-------|-------------|
| Deep Learning | Build and train CNN + LSTM models |
| Computer Vision | Extract features from images using VGG16 |
| NLP | Preprocess text data and generate captions |
| Transfer Learning | Use pre-trained VGG16 model |
| Python & TensorFlow | Hands-on implementation |

---

## 🗂️ Project Structure

```
image-caption-generator/
│
├── Image_Caption_Generator.ipynb   ← Main notebook (run this!)
├── requirements.txt                ← Python dependencies
├── README.md                       ← This file
└── sample_images/                  ← Place your test images here
```

---

## 📦 Dataset

This project uses the **Flickr8k Dataset**, which contains:
- **8,091 images**
- **5 captions per image** (40,455 captions total)

### How to Download

**Option 1: Kaggle (Recommended)**
1. Go to: https://www.kaggle.com/datasets/adityajn105/flickr8k
2. Download and extract to your project folder

**Option 2: Direct Request**
- Request from: https://forms.illinois.edu/sec/1713398

---

## 🚀 Quick Start

### Step 1: Clone or Download the Project
```bash
git clone https://github.com/kkrgenaiinnovations/image-caption-generator.git
cd image-caption-generator
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Download Dataset
Download Flickr8k dataset and place in your project folder.

### Step 4: Open the Notebook
```bash
jupyter notebook Image_Caption_Generator.ipynb
```

### Step 5: Run All Cells
Follow the step-by-step instructions inside the notebook!

---

## 🏗️ Model Architecture

```
Input Image (224x224x3)
        ↓
   VGG16 (CNN)          ←── Pre-trained on ImageNet (Transfer Learning)
        ↓
  Image Features (4096)
        ↓
   Dense Layer (256)
        ↓
        ┌─────────────────────────────────┐
        │         Merge Layer             │  ←── Image + Text features combined
        └─────────────────────────────────┘
                       ↑
        Word Embeddings (256)
                       ↑
         Input Text (Partial Caption)
                       ↑
            LSTM Layer (256)
        ↓
   Dense Layer (Vocab Size)
        ↓
    Softmax Output
        ↓
   Next Word Prediction
```

---

## 📊 Results

| Metric | Score |
|--------|-------|
| BLEU-1 | ~0.55 |
| BLEU-2 | ~0.32 |
| Training Epochs | 20 |
| Dataset | Flickr8k |

---

## 💡 Sample Output

| Image | Generated Caption |
|-------|-------------------|
| Dog running in park | "a brown dog is running through the grass" |
| Child on bicycle | "a young child riding a bicycle on a path" |
| People at beach | "a group of people standing on a sandy beach" |

---

## 🛠️ Technologies Used

- **Python 3.8+**
- **TensorFlow 2.x / Keras**
- **VGG16** (Pre-trained CNN)
- **LSTM** (Sequence Model)
- **NLTK** (Natural Language Toolkit)
- **NumPy & Pandas**
- **Matplotlib**

---

## 📚 About KKR GenAI Innovations

**KKR GenAI Innovations** is a global IT solutions provider specializing in:
- AI-driven technologies
- Digital transformation
- Training programs for IT/non-IT professionals and students

> *"Future-proof businesses by delivering AI-powered solutions, cutting-edge digital technologies, and training programs."*

### 📬 Contact Us

| Channel | Link |
|---------|------|
| 🌐 Website | [kkrgenaiinnovations.com](https://kkrgenaiinnovations.com/) |
| 📧 Email | info@kkrgenaiinnovations.com |
| 💬 WhatsApp | [+1 470-861-6312](https://wa.me/14708616312) |
| 🐦 Twitter/X | [@kkr_genai_](https://x.com/kkr_genai_) |
| 📘 Facebook | [kkrgenaiinnovations](https://www.facebook.com/kkrgenaiinnovations) |
| 📸 Instagram | [@kkrgenaiinnovations](https://www.instagram.com/kkrgenaiinnovations/) |
| 💼 LinkedIn | [KKR GenAI Innovations](https://www.linkedin.com/company/kkr-genai-innovations/about/) |

---

## 📄 License

This project is created for **educational purposes** by KKR GenAI Innovations.

---

<p align="center">Made with ❤️ by <a href="https://kkrgenaiinnovations.com/">KKR GenAI Innovations</a></p>
