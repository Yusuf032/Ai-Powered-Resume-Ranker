🧠 AI Powered Resume Ranker

An AI-based Resume Ranking System that analyzes resumes and ranks candidates according to their relevance to a given job description using Natural Language Processing (NLP) and semantic similarity.

This system automatically extracts text from resume PDFs using OCR, converts them into embeddings using Sentence-BERT, and ranks candidates based on cosine similarity with the job description.

🚀 Features

✔ Extract text from PDF resumes using OCR (Tesseract)
✔ Convert PDF pages into images using pdf2image
✔ Process large resume datasets automatically
✔ Generate semantic embeddings using Sentence-BERT
✔ Calculate cosine similarity between resumes and job description
✔ Rank candidates based on relevance score
✔ Export ranking results to CSV file

🏗️ Project Workflow
Resume PDFs
      ↓
PDF → Image Conversion (pdf2image)
      ↓
OCR Text Extraction (Tesseract)
      ↓
Resume Text Dataset
      ↓
Sentence-BERT Embeddings
      ↓
Job Description Embedding
      ↓
Cosine Similarity Calculation
      ↓
Resume Ranking
      ↓
CSV Output
🧰 Technologies Used
Component	Technology
Language	Python
OCR	Tesseract
PDF Processing	pdf2image
NLP Model	Sentence-Transformers
Similarity Metric	Cosine Similarity
Data Processing	Pandas
Environment	Google Colab
📂 Dataset

The project uses the Resume Dataset (PDF) from Kaggle:

https://www.kaggle.com/datasets/hadikp/resume-data-pdf

This dataset contains multiple resume PDFs used for testing resume extraction and ranking.

⚙️ Installation

Install required dependencies:

pip install pytesseract pdf2image sentence-transformers pandas

Also install system dependencies:

poppler-utils
tesseract-ocr
▶️ Usage
1️⃣ Mount Google Drive

The dataset ZIP file is loaded from Google Drive.

drive.mount('/content/drive')
2️⃣ Extract Dataset
zipfile.ZipFile(...).extractall("/content/resumes")

This extracts resume PDFs.

3️⃣ Convert PDFs to Text (OCR)

Each PDF is converted into images and processed using Tesseract OCR.

text += pytesseract.image_to_string(img)
4️⃣ Generate Resume Embeddings

The project uses Sentence-BERT:

model = SentenceTransformer("all-MiniLM-L6-v2")

Resumes and job description are converted into vector embeddings.

5️⃣ Compute Similarity

Cosine similarity is calculated between each resume and the job description.

cosine_similarity(resume_embeddings, job_embedding)
6️⃣ Rank Resumes

Resumes are sorted by similarity score.

results.sort_values(by="Score", ascending=False)
7️⃣ Export Results

Final ranking results are saved as:

resume_ranking_results.csv
📊 Example Output
Resume	Score
resume_45.pdf	0.84
resume_12.pdf	0.79
resume_90.pdf	0.76

Higher score = better match with job description.

📁 Project Structure
AI_Powered_Resume_Ranker
│
├── AI_Powered_Resume_Ranker.ipynb
├── dataset.zip
├── resumes/
│   ├── resume1.pdf
│   ├── resume2.pdf
│
├── resume_ranking_results.csv
└── README.md
🎯 Applications

HR resume screening

Applicant Tracking Systems (ATS)

Automated candidate shortlisting

Recruitment automation

Resume recommendation systems

🔮 Future Improvements

Skill extraction using Named Entity Recognition (NER)

Resume classification (ML models)

Experience extraction

Skill gap analysis

Streamlit dashboard for recruiters

Learning-to-Rank models

👨‍💻 Author

Yusuf Khan

AI / Machine Learning Enthusiast
Interested in NLP, Deep Learning, and AI automation systems.
