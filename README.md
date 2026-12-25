# AI Resume Analyzer

An AI-powered resume screening and job-matching application that analyzes candidate resumes against job requirements using Large Language Models (LLMs).

The application extracts candidate information, evaluates technical skills and experience, identifies missing qualifications, and generates an overall job-matching score.

## Key Features

- **PDF & DOCX Support:** Extracts text from PDF and Word resumes.
- **AI-Powered Resume Parsing:** Uses Groq LLM APIs to extract candidate details.
- **Skill Matching:** Compares candidate skills with job requirements.
- **Experience Evaluation:** Checks whether candidates meet experience requirements.
- **Missing Skills Detection:** Identifies important skills and qualifications missing from a resume.
- **Match Percentage:** Generates an overall candidate-job compatibility score.
- **Candidate Ranking:** Processes multiple resumes and identifies top and lowest-scoring candidates.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Groq API | LLM-powered resume analysis |
| Pydantic | Structured data validation |
| PyPDF | PDF text extraction |
| Python-docx | Word document extraction |
| Python-dotenv | Environment variable management |

## Project Structure

```text
AI-Resume-Analyzer/
│
├── resumes/              # Input resumes (not tracked in Git)
│
├── src/
│   └── day5/
│       └── __init__.py
│
├── resume_analyzer.py    # Main application
├── pyproject.toml        # Project configuration
├── uv.lock               # Dependency lock file
├── .python-version       # Python version configuration
├── .env                  # API credentials (not tracked)
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/jaiswalritesh150-art/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
```

### 2. Install dependencies

```bash
pip install groq python-dotenv pydantic pypdf python-docx
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your own Groq API key.

### 4. Add resumes

Create a folder named `resumes` in the project root and place candidate resumes inside it.

Supported formats:
- PDF (`.pdf`)
- Word (`.docx`)

### 5. Run the application

```bash
python resume_analyzer.py
```

The application processes available resumes and generates candidate matching scores and evaluation details.

## Example Output

```text
Processing: Candidate_1.pdf
Score: 85.0

Processing: Candidate_2.pdf
Score: 73.0

TOP 2 CANDIDATES

Candidate 1 - 85.0%
Candidate 2 - 73.0%
```

The evaluation includes:

- Candidate name
- Matching skills
- Missing important skills
- Experience requirement status
- Overall match percentage
- Final candidate verdict

*Scores above are illustrative examples.*

## Security & Privacy

- API credentials are stored in environment variables.
- `.env` is excluded from version control.
- Personal resume files are excluded from the repository.
- Candidate documents should be handled with appropriate privacy and consent.

## Future Improvements

- Duplicate resume detection.
- More consistent and explainable scoring.
- Interactive dashboard for HR teams.
- Export candidate reports to PDF or Excel.
- Improved candidate filtering and ranking.

## Author

**Ritesh Jaiswal**

B.Tech – Artificial Intelligence & Machine Learning

GitHub: [jaiswalritesh150-art](https://github.com/jaiswalritesh150-art)

---

*Built as an AI/ML learning project to explore LLM integration, document processing, structured data extraction, and automated candidate evaluation.*
