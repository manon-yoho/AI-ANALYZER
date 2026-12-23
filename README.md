AI Resume Analyzer
​Purpose
​Designed to help users evaluate their resumes against target job descriptions, streamlining the screening process through automated skills extraction, scoring, and actionable feedback.
​Features & Workflow
​File Upload & Type Check: Supports text (.txt), documents (.docx), and PDFs. Enforces strict file size limits and blocks unsupported formats to prevent processing failures.
​Structured LLM Extraction: Uses a tailored prompt to extract skills, categorize them, calculate a match score, and provide clear reasoning.
​Reliability & Retry Loop: Validates generated JSON. If parsing fails, it automatically retries up to 3 times with an explicit instruction to return valid JSON.
​How the LLM Processes Resumes
​1. System Prompt Instructions: Defines the required JSON schema (skills: list[str], score: int, reasoning: str) and enforces exact matching rules.
​2. Skill Extraction & Normalization: Extracts tools, programming languages, frameworks, and domain expertise. Normalizes variants (e.g., postgres -> postgresql) for consistency.
​3. Scoring & Reasoning: Evaluates depth and breadth of skills against typical industry tiers, outputting a numeric score and a concise justification aligned with the resume's content.
