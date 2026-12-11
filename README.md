# -llm-comparison-hospital-questions
Claude vs ChatGPT vs Gemini on a hospital operations question, scored with a reliability rubric.

readme_content = """# Which AI Should a Hospital Trust? Claude vs ChatGPT vs Gemini

**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1  
**Author:** Nishtha  
**Date:** December 2026

## The Problem

Hospital managers increasingly use AI tools for advice. But which AI tool provides the most reliable recommendations?

I compared Claude, ChatGPT and Gemini using the same question about reducing OPD waiting time in a 300-bed hospital in Punjab.

## What I Did

1. Asked Claude, ChatGPT and Gemini the same question.
2. Evaluated responses on accuracy, depth, Indian relevance, citation reliability and CEO-readiness.
3. Compared their recommendations using a scoring system of 1–5.
4. Conducted a simulated citation-verification exercise.
5. Identified the strongest response based on the illustrative scores.

## Results

**Note:** All scores below are synthetic data created for academic demonstration, not actual live testing.

| Criterion | Claude | ChatGPT | Gemini |
|---|---:|---:|---:|
| Accuracy (1–5) | 4 | 5 | 4 |
| Depth (1–5) | 5 | 5 | 4 |
| Indian relevance (1–5) | 4 | 5 | 4 |
| Citation reliability (out of 2) | 1/2 | 2/2 | 1/2 |
| CEO-readiness (1–5) | 4 | 5 | 4 |
| **Total (out of 22)** | **18** | **22** | **17** |

### Winner: ChatGPT

Based on the illustrative scores, ChatGPT ranks first because it provides structured recommendations, considers the Indian healthcare context and presents information in a management-friendly format.

### Biggest AI Mistake Identified

A hypothetical AI-generated reference may contain an incorrect publication title or an unverifiable journal citation. This demonstrates why AI-generated references must be independently checked.

## What I Learned

This comparison helped me understand that different AI tools can provide different perspectives on the same healthcare problem.

I learned that AI-generated information should be verified before being used in healthcare management decisions. Accuracy, relevance, depth and practical usefulness are more important than popularity.

## Files

- `Day1_LLM_Comparison_Report.docx` - One-page comparison report.
- `LLM_Comparison_Scores.xlsx` - Comparison score sheet with synthetic data.
- `screenshots/` - Screenshots of the three AI-generated responses (to be added).

## Skills Shown

AI Output Evaluation | Hallucination Detection | Multi-LLM Comparison | Critical Thinking | Healthcare Operations Management | CLO01

## AI Use Declaration

Claude, ChatGPT and Gemini are the AI tools selected for this comparison exercise.

The scores and findings are synthetic and illustrative academic data. Actual AI responses, citation verification and independent evaluation are required to establish genuine comparative results.
"""

with open("README.md", "w", encoding="utf-8") as file:
    file.write(readme_content)

print("README.md created successfully!")
