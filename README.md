# AI Placement Preparation Platform

An AI-powered web application designed to help college students prepare for placements through resume analysis, ATS skill matching, mock interviews, assessments, and personalized learning recommendations.

## Problem Statement

Students often rely on separate tools for technical preparation, aptitude practice, resume improvement and interview training. This platform integrates these activities and provides personalized feedback based on actual assessment performance.

## Objectives

- Assess technical, coding, aptitude and communication skills.
- Identify job-specific skill gaps and recommend resume improvements.
- Provide AI-assisted mock interview feedback.
- Generate personalized learning roadmaps and practice recommendations.
- Enable staff and administrators to monitor student performance.

## Key Features

### 1. Resume Analysis and Career Recommendations

Students upload a text-based PDF resume. PDFMiner extracts the text, while spaCy, keyword matching and regular expressions identify skills, academic information and profile details. Extracted skills and CGPA are passed to a separate career recommendation module to suggest companies and job roles. Resume parsing also supports automatic profile completion.

### 2. ATS Resume Scoring

The student selects a job description and uploads a resume. The system detects recognized skills in both documents and identifies matching and missing skills.

**ATS match score = (Matching skills / Detected required skills) × 100**

For example, matching 6 of 8 detected required skills results in a 75% match score. Gemma 3 provides job-specific feedback, relevant keywords, resume improvement suggestions, a revised professional summary and suggested bullet-point rewrites based on existing resume information. The score is an internal skill-match indicator, not an employer's official ATS result.

### 3. AI-Powered Mock Interview

The application collects interview answers and uses Gemma 3 to evaluate technical correctness and communication. Its evaluation prompt is designed for five answers, with individual scores out of 10 and an overall score out of 100. The feedback includes identified mistakes, improved answers, strengths, weaknesses, study recommendations and an improvement plan. Interview scores and feedback are stored for later review.

### 4. Facial Expression Classification

The application integrates a trained TensorFlow/Keras model stored in `model.h5`. OpenCV decodes submitted image frames and resizes them to 224 × 224 pixels. NumPy normalizes pixel values before model inference. The model returns a predicted expression label and confidence value from seven categories: anger, disgust, fear, happiness, neutrality, sadness and surprise.

This experimental visual feedback is not a reliable measure of internal emotions, competence or employability and should not be used to make hiring decisions. Interview answer evaluation is a separate feature.

### 5. Student Assessments

| Assessment | Evaluation method |
| --- | --- |
| Technical | Comparison with stored correct answers |
| Aptitude | Comparison with stored correct answers |
| Coding | AI-assisted review of submitted logic and expected answers |
| Communication | AI-assisted review of relevance, grammar, clarity and vocabulary |

Question-level answers, marks and feedback are stored in SQLite. The coding evaluator reviews submitted code as text; it does not execute code against automated test cases.

### 6. Personalized Skill Analysis and Learning Roadmap

After a student completes all four assessment categories, the system retrieves their latest scores and answer-level feedback. The overall assessment score is calculated as the average of the four category percentages. Gemma 3 analyzes the evidence to generate:

- Overall performance summary and category-wise strengths and weaknesses.
- Weak concepts and priority skills to learn.
- Week-by-week learning roadmap and daily practice activities.
- Recommended projects and follow-up assessments.

The application validates required JSON fields and retries invalid AI responses up to three times.

### 7. Student, Staff and Admin Portals

| Portal | Responsibilities |
| --- | --- |
| Student | Manage profile, upload resumes, take assessments, practice interviews and view recommendations |
| Staff | Manage questions, monitor student progress and review individual results |
| Admin | Manage job descriptions and review student, staff, assessment and interview records |

## System Architecture

```mermaid
flowchart TD
    U["Student / Staff / Admin"] --> UI["Web interface - HTML templates"]
    UI --> B["Flask application"]
    B --> DB["SQLite database"]
    B --> R["Resume and ATS analysis"]
    B --> A["Assessment and interview evaluation"]
    B --> S["Skill analysis and learning roadmap"]
    B --> V["Image preprocessing"]
    R --> N["PDFMiner / spaCy / keyword matching"]
    R --> C["Career recommendation module"]
    R --> L["Ollama - Gemma 3 4B"]
    A --> L
    S --> L
    V --> M["TensorFlow / Keras model"]
```

Flask coordinates user requests, sessions, validation, database operations, model inference and result rendering. Specialized modules process resumes, calculate scores, classify facial expressions and generate AI feedback.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Flask | Backend routing, web application and integration |
| HTML / Jinja | Web interface templates |
| SQLite | User records, assessments, interviews and job descriptions |
| Gemma 3 (4B) | Generative AI for evaluation and recommendations |
| Ollama | Local LLM runtime and model integration |
| spaCy / NLTK | Natural language processing and text processing |
| PDFMiner | Resume PDF text extraction |
| OpenCV | Image decoding and preprocessing |
| TensorFlow / Keras | Trained facial expression model inference |
| NumPy | Image normalization and numerical processing |
| Regular expressions | Keyword matching and profile data extraction |
| JSON | Structured AI responses |

## Generative AI Integration

The application communicates with the `gemma3:4b` model through Ollama. Task-specific prompts provide input evidence, evaluation criteria and expected JSON output structures. The LLM supports resume feedback, open-ended assessment evaluation, mock interview feedback and personalized learning recommendations.

Deterministic scoring is used for objective assessments and ATS skill matching, while generative AI provides contextual feedback. Generated feedback can contain errors and should be reviewed.

## Application Workflow

1. Register and sign in to the student portal.
2. Upload a resume to extract profile information and receive career suggestions.
3. Select a job description and review the ATS match score and skill gaps.
4. Complete technical, coding, aptitude and communication assessments.
5. Receive personalized skill analysis and a learning roadmap.
6. Practice mock interviews and review AI-generated feedback.
7. Track performance through the student, staff and admin dashboards.

## Database Design

| Table | Purpose |
| --- | --- |
| students | Student accounts and profiles |
| teachers | Staff accounts |
| questions | Assessment questions and expected answers |
| test_results | Assessment scores and attempt history |
| student_test_answers | Answers, marks and AI feedback |
| interview_results | Interview scores, expression labels and feedback |
| job_descriptions | Company roles and requirements |
| skill_analyses | Personalized analyses and source assessment references |

## Project Outputs and Screenshots

Actual application screenshots are not yet attached. Planned examples include:

| Module | Output to showcase |
| --- | --- |
| Student dashboard | Scores, history and progress |
| Resume analysis | Extracted skills and career recommendations |
| ATS analysis | Match score, missing skills and resume suggestions |
| Mock interview | Interview interface and answer-level feedback |
| Facial expression classification | Predicted expression category |
| Assessments | Questions, scores and feedback |
| Skill recommendations | Strengths, gaps and learning roadmap |
| Staff dashboard | Student performance and question management |
| Admin dashboard | User records, job descriptions and performance overview |

<!-- After uploading screenshots, insert actual image links here, for example:
### ATS Analysis
![ATS analysis output](screenshots/ats-analysis.png)
-->

## Project Presentation and Documentation

The following materials can be added when available:

- `docs/Project-Presentation.pptx` — project overview, methodology, architecture and results
- `docs/System-Architecture.png` — detailed architecture diagram
- `docs/Project-Report.pdf` — project report, if authorized for public sharing
- `screenshots/` — actual module-wise application outputs
- Demo video link — recorded walkthrough of the working application

The Mermaid architecture diagram above is included. Presentation files, screenshots and demo videos have not yet been attached.

## Project Structure and Setup Requirements

The complete application references the following components:

```text
project/
  app.py                # Main Flask application (suggested filename)
  main.py               # Career prediction and role recommendation module
  model.h5              # Trained expression classification model
  linkedin skill        # Skill reference list
  templates/            # HTML templates
  static/               # Frontend assets and upload directories
  students.db           # Database initialized by the application
```

The full application requires its source modules, templates, trained model, dependencies, spaCy English model and NLTK stopwords. Install Ollama and make the LLM available locally with:

```bash
ollama pull gemma3:4b
```

## Current Status and Limitations

This repository currently documents the project. The complete source code, frontend assets, trained model and career recommendation module have not yet been published here, so a standalone installation cannot be verified.

Before publication or deployment, remove hardcoded credentials, implement password hashing, configure secrets securely, protect student uploads and personal information, and test the application. The underlying career recommendation algorithm and model training details require separate source files to verify.

## Future Enhancements

- Sandboxed coding execution with automated test cases.
- Adaptive assessments based on skill gaps.
- Expanded job-specific skill matching.
- Longitudinal progress tracking.
- Improved accessibility, security and privacy controls.

## Conclusion

The AI Placement Preparation Platform combines conventional scoring, natural language processing, generative AI and computer vision to support structured placement preparation and personalized student learning.
