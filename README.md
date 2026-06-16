# 📄 AI Resume Analyzer

An intelligent, AI-powered resume analysis web application that evaluates resumes, matches them against job descriptions, and provides detailed feedback on how to optimize them for industry roles.

---

## 🚀 How It Helps Students & Job Seekers

Landing a job or internship in tech (AI/ML, Data Science, Software Engineering) can be challenging. This tool acts as an **AI Career Mentor** to help you stand out:

*   **ATS Alignment & Score Optimization**: Upload a job description alongside your resume to see how well you match. Learn exactly which keywords are missing and adjust your resume before applying.
*   **Gap Identification**: Understand what skills you currently possess and, more importantly, which key technical/soft skills you are missing for your desired roles.
*   **Actionable Learning Paths**: Get direct suggestions for online courses, certifications, and project ideas to build credentials and fill your skill gaps.
*   **Strengths & Weaknesses Assessment**: Receive an objective evaluation of your resume's strengths (to highlight) and weaknesses (to correct).

---

## 🛠️ How It's Made (Tech Stack)

The application is built using modern Python frameworks and state-of-the-art AI models:

*   **Frontend & UI**: Built with **Streamlit**, offering a highly interactive and responsive web interface.
*   **Generative AI Core**: Integrates with the modern **Google Gemini API** (specifically `gemini-2.5-flash`) for human-like HR-level parsing, evaluation, and recommendation.
*   **PDF Extraction**: 
    *   **`pdfplumber`**: For high-fidelity text extraction from standard digital PDFs.
    *   **`pdf2image` + `pytesseract` (Tesseract OCR)**: Fallback pipeline to extract text from scanned or image-only resumes.
*   **Environment Management**: Uses `python-dotenv` for secure storage and loading of API credentials.

---

## 📂 Project Structure

```
├── RESUME-ANALYZER--main/
│   ├── app.py                  # Main Streamlit web application
│   ├── requirements.txt        # Python dependencies
│   ├── resume_builder.ipynb    # Jupyter notebook for prototyping
│   ├── .env                    # (Local only) Gemini API key
│   └── resume 2025.pdf         # Sample resume PDF
├── .gitignore                  # Prevents pushing sensitive files to GitHub
├── LICENSE                     # MIT License
└── README.md                   # This documentation
```

---

## ⚙️ Local Setup Instructions

Follow these steps to run the application on your computer:

### 1. Prerequisites
Make sure you have Python installed (Python 3.10 or 3.11 is recommended).

### 2. Clone the Repository
```bash
git clone https://github.com/RAJA00007/resume-analyzer-2.0.git
cd resume-analyzer-2.0
```

### 3. Set Up Virtual Environment & Install Dependencies
Navigate into the project directory, set up a virtual environment, and install dependencies:
```bash
cd RESUME-ANALYZER--main
python -m venv venv

# Activate on Windows:
.\venv\Scripts\activate

# Activate on macOS/Linux:
source venv/bin/activate

# Install required packages
pip install -r requirements.txt
```

### 4. Set Up the API Key
1. Get a free Gemini API key from **[Google AI Studio](https://aistudio.google.com/)**.
2. Create a file named `.env` in the `RESUME-ANALYZER--main` directory:
   ```env
   GOOGLE_api=YOUR_GEMINI_API_KEY
   ```

### 5. Install System Dependencies for OCR (Optional)
If you want to parse scanned or image-based PDF resumes:
*   Install **[Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki)** and add it to your system PATH.
*   Install **[Poppler](https://github.com/oschwartz10612/poppler-windows/releases/tag/v24.08.0-0)** and add its `/bin` directory to your system PATH.

### 6. Run the App
Launch the Streamlit web server:
```bash
streamlit run app.py
```
The app will open automatically in your browser at `http://localhost:8501`.

---

## ⚖️ License

This project is licensed under the **MIT License**. See the [LICENSE](RESUME-ANALYZER--main/LICENSE) file for details.
