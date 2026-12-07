## Review 4 - Improve

### Individual Portfolio and RAG Application

- [Complete Review 4 Record](https://github.com/ab2737/angelo-selfhost-cicd/blob/main/REVIEW-4.md)
- [Live Portfolio](https://angelobustamanteselfhost.com/portfolio/)
- [Live Academic Assistant](https://angelobustamanteselfhost.com/portfolio/assistant.html)
- [Source Code Repository](https://github.com/ab2737/angelo-selfhost-cicd)
- [Peer Feedback and Improvements](https://github.com/ab2737/angelo-selfhost-cicd/issues)
- [Application Evaluation](https://angelobustamanteselfhost.com/portfolio/assistant.html#checks)

### Personal Contribution

I improved my financial analyst portfolio based on feedback
from Bryan Fontanez, added professional experience and
leadership sections, and moved the Academic Assistant to
a standalone page. I documented the improvements, peer
feedback, and evaluation results in my Review 4 record.

## 1. Portfolio and Career Research

### Target Career

My target career is Financial Analyst. My portfolio demonstrates
skills in financial reporting, revenue forecasting, statistical
analysis, data validation, and quantitative analysis.

### Final Case Studies

- **J&J Chocolates E-Commerce Behavior Analysis:** Analyzed
  customer transactions to identify spending patterns and
  opportunities to improve revenue.

- **Florida Restaurant Revenue Forecast:** Analyzed 48 months
  of historical sales data using seasonal indexing and linear
  regression to forecast monthly revenue. The model achieved
  a 2.29% MAPE.

Both projects include links to their completed reports.

### Peer Review

**Reviewer:** Bryan Fontanez

Bryan correctly identified Financial Analyst as my target role.
He identified revenue forecasting as one of my skills and
connected it to my Florida Restaurant Revenue Forecast project.

Bryan recommended two improvements:

1. Add an experience and leadership section showing my
   professional experience and student organization involvement.
2. Move the Academic Assistant to a separate page accessible
   through the Projects section.

### Improvements Implemented

Based on Bryan's feedback, I added professional experience
and leadership sections that highlight my tutoring, research,
fraternity presidency, and ALPFA Treasurer experience.

I emphasized budgeting, financial reporting, quantitative
analysis, and data validation because these skills are
relevant to financial analyst positions.

I also moved the Academic Assistant into a standalone
HTML page that opens in a new browser tab. This keeps
the portfolio focused on my professional qualifications
while maintaining access to the complete application.

### Peer Retest

Bryan reviewed the updated portfolio.

Bryan believed that all the improvements he said have
been made and corrected and thinks everything seems good

### Evidence

- [Peer Feedback Issues](https://github.com/ab2737/angelo-selfhost-cicd/issues)
- [Updated Portfolio Code](https://github.com/ab2737/angelo-selfhost-cicd/blob/main/portfolio/index.html)
- [Portfolio Commit History](https://github.com/ab2737/angelo-selfhost-cicd/commits/main/portfolio/index.html)

## 2. Individual RAG App and Technical Research

### Application Overview

The Academic Assistant helps NJIT students find information
about official transcripts and academic calendars.

The application imports three public NJIT Registrar notes
and uses word-based retrieval with cosine similarity to
identify relevant passages.

Supported answers include citations that allow users to
verify information directly through NJIT's website.

### Peer Evaluation

**Reviewer:** Bryan Fontanez

The peer evaluation included a supported question and an
unsupported question to examine retrieval accuracy,
citation reliability, and application limitations.

| Test Question | Expected Result | Initial Result | Retest Result |
|---|---|---|---|
| Where can I order an official transcript? | National Student Clearinghouse (REG-1) | Found the result | Found the result |
| What is the transcript fee? | Insufficient information | Found the result | Found the result |

### Improvements Implemented

I moved the Academic Assistant into its own dedicated
page to improve navigation and usability.

The application preserves its source records, browser
storage, retrieval logic, citations, and evaluation tools.

### Evaluation and Retest

The assistant includes six retrieval and citation checks,
covering four supported questions and two unsupported
questions.

The updated standalone assistant passed all six checks
during local JavaScript testing.

[Insert the actual hosted evaluation and peer retest results.]

### Limitations

- The application currently contains only three Registrar notes.
- Word-based retrieval may struggle with unfamiliar wording.
- The assistant cannot answer questions unsupported by its sources.
- Imported notes are stored locally within the user's browser.

### Evidence

- [Academic Assistant Code](https://github.com/ab2737/angelo-selfhost-cicd/blob/main/portfolio/assistant.html)
- [Assistant Commit History](https://github.com/ab2737/angelo-selfhost-cicd/commits/main/portfolio/assistant.html)
- [Source and Import Records](https://angelobustamanteselfhost.com/portfolio/assistant.html#sources)
- [Retrieval Checks](https://angelobustamanteselfhost.com/portfolio/assistant.html#checks)
- [GitHub Deployment Runs](https://github.com/ab2737/angelo-selfhost-cicd/actions)

## 3. Personal Contribution and Reflection

I developed and maintained my portfolio and Academic Assistant,
conducted career research, documented my projects, and used
peer feedback to improve the overall user experience.

I used ChatGPT to assist with HTML development, troubleshooting,
and organizing documentation. I reviewed and implemented the
changes through GitHub.

This review helped me understand the importance of user
feedback, clear navigation, reliable source citations,
and testing improvements before completing a release.

## Final Status

The portfolio and standalone Academic Assistant are available
through the hosted website. The project records, source code,
and evaluation tools are linked above.
