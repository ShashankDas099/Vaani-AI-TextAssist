<h1 align="center">🧠 VAANI AI – TextAssist</h1>

<p align="center">
  <strong>An AI-powered document assistant that extracts text from PDFs, answers questions using Google Gemini AI, and converts text into speech for enhanced accessibility.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask" />
  <img src="https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=for-the-badge&logo=google" />
  <img src="https://img.shields.io/badge/OCR-Tesseract-5C2D91?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Text--to--Speech-gTTS-FF6F00?style=for-the-badge" />
</p>

---

## 🌐 Live Demo

🚀 **Try the application here:**

**https://vaani-ai-textassist-1.onrender.com/**

---

# 📖 Overview

**VAANI AI – TextAssist** is an intelligent document assistant that enables users to interact with PDF documents using Artificial Intelligence.

The application extracts text from uploaded PDF files using **OCR (Tesseract OCR)**, processes the extracted content, and leverages **Google Gemini AI** to answer questions, simplify information, and improve accessibility through **Text-to-Speech (gTTS)**.

The project is designed to reduce the effort of manually reading lengthy documents by allowing users to ask questions directly from the document.

---

# ✨ Features

- 📄 Upload PDF documents
- 🔍 OCR-based text extraction
- 🤖 AI-powered Question Answering
- 📝 Intelligent document understanding
- 🔊 Text-to-Speech conversion
- ⚡ Fast Flask backend
- 🌐 Clean and responsive web interface
- 📚 Simplified document learning

---

# 🎯 Target Users

- 🎓 Students
- 👨‍🏫 Teachers
- 📚 Researchers
- 👨‍💻 Developers
- ♿ Accessibility users
- 📖 Anyone working with PDF documents

---

# 🛠 Tech Stack

## Backend

- Python
- Flask

## Artificial Intelligence

- Google Gemini API
- Google Generative AI SDK

## OCR

- Tesseract OCR
- PyMuPDF (fitz)
- Pillow

## Text-to-Speech

- Google Text-to-Speech (gTTS)

## Frontend

- HTML5
- CSS3
- JavaScript

---

# 🏗 Project Architecture

```text
              PDF Upload
                   │
                   ▼
          OCR (Tesseract OCR)
                   │
                   ▼
        Extracted Text Processing
                   │
                   ▼
          Google Gemini AI
         ┌─────────┴─────────┐
         ▼                   ▼
 Question Answering   Text Simplification
         │
         ▼
   Text-to-Speech (gTTS)
         │
         ▼
         User
```

---

# 📂 Project Structure

```text
VAANI-AI-TEXTASSIST/
│
├── templates/
│   ├── index.html
│   └── qa.html
│
├── uploads/
├── outputs/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
└── .env
```

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/ShashankDas099/Vaani-AI-TextAssist.git
```

Move into the project directory

```bash
cd Vaani-AI-TextAssist
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### Linux/macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
```

---

# ▶ Running the Application

```bash
python app.py
```

Open your browser and visit

```
http://127.0.0.1:5000
```

---

# 🚀 Workflow

1. Upload a PDF document.
2. Extract text using OCR.
3. Process extracted content.
4. Ask questions about the document.
5. Google Gemini generates intelligent responses.
6. Convert text into speech if required.

---

# 📸 Screenshots

> Replace the images below with your own screenshots.

<p align="center">
<img width="900" src="YOUR_SCREENSHOT_1">
</p>

<p align="center">
<img width="900" src="YOUR_SCREENSHOT_2">
</p>

<p align="center">
<img width="900" src="YOUR_SCREENSHOT_3">
</p>

---

# 🚀 Future Enhancements

- 📄 Multiple document support
- 🌍 Multi-language translation
- 📝 AI document summarization
- 🎤 Voice-based interaction
- 📚 Chat history
- 👤 User authentication
- ☁ Cloud deployment improvements
- 📱 Mobile responsive interface

---

# 👥 Development Team

<table>
<tr>
<th>Name</th>
<th>Role</th>
</tr>

<tr>
<td><strong>Raj Mishra</strong></td>
<td>Frontend Development (HTML, CSS, JavaScript & UI/UX)</td>
</tr>

<tr>
<td><strong>Sumit Kumar Singh</strong></td>
<td>Backend Development, Flask Integration & Deployment</td>
</tr>

<tr>
<td><strong>Shashank Das</strong></td>
<td>Backend Development, AI Integration (Google Gemini), OCR & Application Logic</td>
</tr>

</table>

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 📄 License

This project is developed for educational and learning purposes.

---

# 🙏 Acknowledgements

This project utilizes several open-source technologies:

- Flask
- Google Gemini API
- Tesseract OCR
- PyMuPDF
- Pillow
- Google Text-to-Speech (gTTS)

Special thanks to the open-source community for making these technologies available.

---

<h3 align="center">⭐ If you found this project useful, consider giving it a Star!</h3>
