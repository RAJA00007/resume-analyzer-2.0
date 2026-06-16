# AI Resume Analyzer — Project Portfolio & Technical Description

## 1. Executive Summary
The **AI Resume Analyzer** is an interactive, web-based application designed to bridge the gap between job seekers and Applicant Tracking Systems (ATS) used by modern employers. By leveraging state-of-the-art Natural Language Processing (NLP) models, the system ingests PDF resumes, extracts their text, and compares them against target job descriptions. 

The application provides candidates with actionable insights, identifying missing keywords, suggesting specific skills to acquire, recommending coursework, and assessing alignment with technical roles (AI/ML, Data Science, Software Engineering).

---

## 2. Key Features & Capabilities

*   **Robust Text Parsing Pipeline**: Ingests resume files in PDF format and extracts textual data. It features a dual-layer extraction engine:
    *   *Direct Parsing*: Uses `pdfplumber` to instantly extract raw characters from digital PDFs.
    *   *OCR Fallback (Optical Character Recognition)*: Falls back to `pdf2image` and `pytesseract` to scan, binarize, and run OCR on image-only or scanned resumes.
*   **Contextual Job Description Matching (ATS Simulation)**: Compares the extracted resume content against an optional job description pasted by the user. It highlights exact matches and lists critical terms/skills present in the job description but absent in the resume.
*   **Intelligent Career Diagnostics**: Evaluates the candidate's strengths and weaknesses and outputs structured guidance regarding suitability for AI/ML, Data Science, or general Software Engineering roles.
*   **Direct Career Roadmap Generation**: Recommends customized certifications, learning tracks, and missing technical skills, ensuring students and job seekers have a clear path to improvement.

---

## 3. Tech Stack & Architecture

### Frontend Layer
*   **Streamlit**: Chosen for its fast development lifecycle, clean reactive components, and responsive design. It manages file uploading, input fields, state preservation, and formatting of AI-generated markdown reports.

### Processing & NLP Layer
*   **Google Gemini 2.5 Flash API**: Serves as the cognitive reasoning engine. The model evaluates structured text through prompt engineering, simulating the evaluation process of a senior recruiter or hiring manager.
*   **pdfplumber**: A light, native Python library for extracting structured layout data and text characters from PDFs.
*   **pytesseract & pdf2image**: Integrates Tesseract OCR for text recovery from rasterized images, ensuring scanned documents are readable.

### Environment & Security
*   **python-dotenv**: Excludes private API credentials from source control, allowing developers to manage keys locally via a `.env` file and stream them securely on production environments using environment variables/secrets.

---

## 4. System Data Flow

```
[User Uploads PDF Resume] 
        |
        +--> (Text present in PDF?) -- Yes --> [Extract text with pdfplumber]
        |                                                 |
        +--> -- No/Scanned --> [Convert to images] --> [pytesseract OCR]
                                                          |
                                                          v
                                            [Consolidated Extracted Text]
                                                          |
                                                          v
[User Inputs Job Description] -------------> [Format Prompt with Gemini]
                                                          |
                                                          v
                                            [Query Gemini 2.5 Flash API]
                                                          |
                                                          v
                                            [Format & Render UI Report]
```

---

## 5. Value Proposition

### For Students
*   **Direct Career Guidance**: Helps students transition from academic coursework to professional job requisitions by aligning their resumes with industry requirements.
*   **Project & Course Ideas**: Provides suggestions for projects and certifications to build a competitive portfolio.

### For Job Seekers
*   **ATS Optimization**: Maximizes the probability of passing automated screening filters by identifying missing keywords and key skills.
*   **Quick Tailoring**: Allows users to dynamically adapt their resume summaries and descriptions to match different job listings.

---

## 6. Future Scope
*   **Interactive Resume Editor**: A built-in editor that allows users to edit and download their optimized resume directly in PDF format.
*   **Mock Interview Simulator**: Integrates LLM-based voice/text chat that asks interview questions based on the uploaded resume and job description.
*   **Multi-Resume Benchmarking**: Lets users upload multiple versions of their resume to see which one aligns best with a target job description.
