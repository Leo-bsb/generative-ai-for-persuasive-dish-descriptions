# 🍽️ Generative AI for Persuasive Dish Descriptions 🎨

[![GitHub stars](https://img.shields.io/github/stars/leo-bsb/generative-ai-for-persuasive-dish-descriptions?style=social)](https://github.com/leo-bsb/generative-ai-for-persuasive-dish-descriptions/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![Hugging Face Spaces](https://img.shields.io/badge/Deploy-Hugging%20Face%20Spaces-brightgreen)](https://huggingface.co/spaces/leo-bsb/generative-ai-for-persuasive-dish-descriptions)
[![Twitter Follow](https://img.shields.io/twitter/follow/leo_bsb?style=social)](https://twitter.com/leo_bsb)

---

## Overview

**Generative AI for Persuasive Dish Descriptions** is a smart, easy-to-use system that crafts mouth-watering, stylistically tailored descriptions for dishes in food delivery apps — all powered by Google Gemini’s lightweight generative models. The system dynamically adapts tone, length, and highlights key ingredients to make every dish irresistible.

Try it live on [Hugging Face Spaces](https://huggingface.co/spaces/leo-bsb/generative-ai-for-persuasive-dish-descriptions).

---

## 🌟 Why This Project Matters

- **Boosts Sales & Engagement:** Persuasive descriptions increase appetite appeal and conversion rates.
- **Customizable Style & Length:** From casual to gourmet tones, short to detailed texts, fit your brand’s voice perfectly.
- **Data-Driven:** Leverages real dish datasets for authentic and relevant descriptions.
- **Lightweight & Fast:** Runs on free-tier Gemini Flash, balancing quality and speed for production-ready use.

---

## 🚀 Features

- **Multi-Style Generation:** Choose from *atraente* (appetizing), *elegante* (elegant), *casual*, or *gourmet* styles.
- **Length Options:** Generate short, medium, or long descriptions to fit different UI needs.
- **Ingredient Highlighting:** Automatically incorporates main ingredients persuasively.
- **Robust Dataset Handling:** Uses Polars for fast and efficient CSV data loading and manipulation.
- **Simple Interface:** Friendly Gradio UI with live generation and random example sampling.
- **API Integration:** Powered by Google Gemini 2.5 Flash Lite for free and efficient generative AI.

---

## 🧠 How It Works

1. **Input:** User enters dish name and main ingredients.
2. **Style & Length Selection:** User selects description tone and size.
3. **Prompt Crafting:** System builds a detailed prompt instructing Gemini to create a persuasive description.
4. **AI Generation:** Gemini generates a natural, mouth-watering description in Brazilian Portuguese.
5. **Output:** Description displayed instantly, ready for use in menus or apps.

---

## 🎯 Use Cases

- Food delivery platforms enhancing menu appeal  
- Restaurant owners creating professional dish descriptions  
- Marketing teams crafting compelling food content  
- AI enthusiasts exploring prompt engineering with generative models  

---

## 💻 Getting Started

### Prerequisites

- Python 3.9+
- Google API key for Gemini:  
  Get yours here ➡️ [Google AI Studio](https://makersuite.google.com/app/apikey)

### Installation

```bash
git clone https://github.com/leo-bsb/generative-ai-for-persuasive-dish-descriptions.git
cd generative-ai-for-persuasive-dish-descriptions
pip install -r requirements.txt
export GOOGLE_API_KEY="your_google_api_key_here"
python app.py
````

### Usage

* Open the interface
* Input the dish name and ingredients
* Choose the desired style and length
* Click **"🎨 Gerar Descrição"** to generate the description
* Use **"🎲 Exemplo Aleatório"** to load real dataset samples

---

## 📊 Performance Highlights

* Fast data loading and sampling using Polars for scalability
* Natural, persuasive Brazilian Portuguese text generation
* Flexible styling that adapts seamlessly to brand voices
* Low latency on lightweight Gemini Flash model
* Handles imperfect or partial inputs gracefully

---

## ⚙️ Customization & Extensibility

* Extend to other languages or cuisines by fine-tuning prompts
* Add new styles or custom length categories
* Integrate with menu management or delivery platforms via API
* Customize prompts to reflect seasonal or promotional campaigns

---

## ⚠️ Limitations

* Optimized specifically for Brazilian Portuguese
* Requires Google API key for model access
* Generated text depends heavily on quality of input data
* Currently limited to 3 style options and 3 length options

---

## 📄 License

MIT License — Free for personal and commercial use. Contributions and improvements welcome!

---

## 👨‍💻 About the Developer

Leonardo Braga — Data Science & AI enthusiast building practical and elegant NLP solutions.
Follow me on [LinkedIn](https://linkedin.com/in/leonardo-borges1).

---

## 🔗 Links

* **Live Demo:** [Hugging Face Space](https://huggingface.co/spaces/leo-bsb/generative-ai-for-persuasive-dish-descriptions)
* **Project Repository:** [GitHub](https://github.com/leo-bsb/generative-ai-for-persuasive-dish-descriptions)

---

Make every dish on your menu irresistible with AI-crafted descriptions that sell themselves. 🍔✨

