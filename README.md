# CrewAI Resume Screening & Job Recommendation System

Multi-agent system (CrewAI + Gemini) that screens resumes against several job descriptions (JDs), ranks the JDs per resume, and gives a confidence score with each recommendation. Top recommendations with low confidence are flagged for human review.

## Run (Google Colab)
1. Upload `resume_screening_crewai.ipynb` to Colab.
2. Add a Colab secret named `GEMINI_API_KEY` and enable notebook access. A free key is available at Google AI Studio.
3. Run all cells. The notebook writes the sample data itself, so it needs no uploads.
4. Download `outputs/` (`recommendations.csv`, `recommendations.json`, `report.md`). Save the notebook with its outputs (File > Save a copy) as the documented execution.

## Architecture
| Agent | Job |
|---|---|
| Resume Parser | Resume text -> `ParsedResume` (skills, experience, education, domains) |
| JD Analyst | JD text -> `ParsedJD` (must-have, nice-to-have, years, domain), run once per JD |
| Matching & Ranking Specialist | Scores and ranks all JDs for a resume -> `ResumeRecommendation` |

Flow: analyse every JD once, then for each resume run a sequential crew (parse, then match/rank). Outputs are validated with Pydantic via `output_pydantic`.

## Confidence score
`final = 0.5 * LLM confidence + 0.3 * must-have skill overlap + 0.2 * margin over the runner-up`. A top recommendation below 0.60 is marked `needs_review`.

## Sample data
`data/resumes/` has 5 dummy resumes (ML, frontend, backend, data science, and an ambiguous full-stack/ML profile). `data/jds/` has 4 dummy JDs. The same files are embedded in the notebook.

## Regenerating the notebook
The notebook is generated from `data/`. Edit the data, then rebuild it with a script like `build_nb.py` (not included in the repo).
