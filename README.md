# Image_Captioning_Model

A deep learning model that generates captions for images using **Xception (CNN)** for feature extraction and **LSTM** for text generation. Trained on the **Flickr8k** dataset, this model learns to describe images in natural language.

---

## 🚀 Project Overview

This project implements an **image captioning system** that takes an image as input and outputs a descriptive natural-language sentence.  
It uses:

- **Xception** as a feature extractor (Encoder)
- **LSTM** as a caption generator (Decoder)

The model learns from the **Flickr8k dataset**, which contains 8,000 images with 5 captions each.

---

## 🧠 Model Architecture

### **1. CNN Encoder – Xception**
- Pretrained on ImageNet
- Removes fully connected layers
- Extracts a high-level **2048-dimensional feature vector**
- Acts as the image encoder

### **2. LSTM Decoder**
- Converts captions to sequences using a tokenizer
- Embedding → LSTM layers generate the next word
- Combines image features + text input
- Outputs the final predicted caption

### **3. Combined Architecture**
Image → Xception → Dense → Feature Vector
Caption Text → Embedding → LSTM
Both → Concatenate → Dense → Softmax (next word)


---

## 📁 Dataset: Flickr8k

The **Flickr8k** dataset includes:
- 8,091 images
- 5 human-written captions per image
- Ideal for small/medium image captioning projects

Dataset contains:
Flickr8k_Dataset/
│── Images/
│── captions.txt


---

## 🛠️ Technologies Used

- Python  
- TensorFlow / Keras  
- Xception (pretrained on ImageNet)  
- NumPy, Pandas  
- Matplotlib  
- NLTK (tokenization)

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/ashishsoni-ai/Image_Captioning_Model.git
cd Image_Captioning_Model

# Install required libraries
pip install -r requirements.txt


#For Testing the Model 
python test.py --image Flicker8k_Dataset/1859941832_7faf6e5fa9.jpg