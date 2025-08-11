Automated Resume Evaluation for Candidate Screening
------------------------------------------------------
------------------------------------------------------
Overview
This proof of concept (PoC) demonstrates an automated pipeline to assist Human Resources (HR) in evaluating job candidates by comparing their resumes against current job openings. The system leverages a Language Learning Model (LLM) to provide structured assessments and feedback. It is designed to streamline the first phase of the recruitment process with minimal manual intervention.

Workflow
Resume Collection
Candidate resumes are collected via email. An automated classification system detects incoming resumes and extracts the attached PDF files, storing them in a predefined location.

Job Availability Check
Before processing a resume, the system checks if the corresponding job position is still available on the Tech9 careers page.

Job Description Retrieval
If the position is still open, the system fetches the latest version of the job description from the Tech9 website.

Resume Parsing
The candidate's PDF resume is converted to plain text using a PDF-to-text converter. This allows the LLM to read and understand the content more effectively.

Profile Evaluation (LLM Agent)
A Language Model agent (e.g., using LangChain + OpenAI GPT-3.5) evaluates the resume against the job description. The evaluation includes:

A match score (0–100)

A summary of the alignment between the resume and job description

A unique trait about the candidate

If the match score is below 60, a rejection email (in Spanish) with constructive feedback is generated

The LLM is prompted to return results in a structured JSON format to allow easy parsing and downstream decision-making.

Decision Routing

If the match score is ≥ 60, the candidate's profile is forwarded to the HR team for further review.

If the score is < 60, the candidate automatically receives a rejection email with specific feedback and suggestions for improvement.