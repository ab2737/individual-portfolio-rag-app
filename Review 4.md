## Review 4 - Improve

### Individual Portfolio and RAG Application

- [Complete Review 4 Record](https://github.com/ab2737/angelo-selfhost-cicd/blob/main/REVIEW-4.md)
- [Live Portfolio](https://angelobustamanteselfhost.com/portfolio/)
- [Live Financial Analyst Assistance](https://angelobustamanteselfhost.com/portfolio/assistant.html)
- [Source Code Repository](https://github.com/ab2737/angelo-selfhost-cicd)
- [Peer Feedback and Improvements](https://github.com/ab2737/angelo-selfhost-cicd/issues)
- [Application Evaluation](https://angelobustamanteselfhost.com/portfolio/assistant.html#checks)

### Personal Contribution

I improved my financial analyst portfolio based on feedback
from Bryan Fontanez, added professional experience and
leadership sections, and moved the Financial Analyst Assistant to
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
2. Move the Financial Analyst Assistant to a separate page accessible
   through the Projects section.

### Improvements Implemented

Based on Bryan's feedback, I added professional experience
and leadership sections that highlight my tutoring, research,
fraternity presidency, and ALPFA Treasurer experience.

I emphasized budgeting, financial reporting, quantitative
analysis, and data validation because these skills are
relevant to financial analyst positions.

I also moved the Financial Analyst Assistant into a standalone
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

The Financial Analyst Assistant helps users understand financial
concepts related to profitability, financial ratios, budgeting,
revenue forecasting, and cash flow.

The application imports five financial reference notes from
OpenStax finance and accounting textbooks. It uses word-based
vector retrieval and cosine similarity to identify relevant passages.

Supported answers include citations that allow users to verify
information directly through the original educational sources.

### Technical Design Choice

I chose vector-based retrieval instead of a graph database because
the application searches a small collection of independent financial
concepts without requiring complex relationships between them.

This approach reduces hosting requirements and allows the
application to operate directly within the browser.

### Peer Evaluation

**Reviewer:** Bryan Fontanez

Bryan evaluated the Financial Analyst Assistant. 
He recommended moving the assistant
to a separate page to improve navigation.

After implementing his feedback, I further developed the application
into a Financial Analyst Assistant to better align it with my
target career.

### Improvements Implemented

- Moved the assistant into a standalone HTML page.
- Replaced Registrar notes with five financial reference notes.
- Added financial ratios, forecasting, budgeting, and cash flow concepts.
- Updated source citations and retrieval evaluation questions.
- Added retrieval scores and passage identifiers to supported answers.
- Preserved browser storage and duplicate-import prevention.

These improvements make the application more relevant to financial
analysts while maintaining transparent and verifiable answers.

### Evaluation Results

| Test Question | Expected Result | Local Test Result |
|---|---|---|
| How do I calculate gross profit margin? | FIN-1 | PASS |
| What is the current ratio? | FIN-2 | PASS |
| What is revenue forecasting? | FIN-3 | PASS |
| What is budget variance analysis? | FIN-4 | PASS |
| What is a cash flow statement? | FIN-5 | PASS |
| How do I predict future sales? | FIN-3 | PASS |
| What is the price of Apple stock today? | Insufficient information | PASS |
| What will Tesla revenue be next year? | Insufficient information | PASS |

The updated Financial Analyst Assistant passed all eight retrieval
and citation checks during local JavaScript testing.

Repeated imports maintained five indexed notes without creating
duplicates.

### Limitations

- The application currently contains five financial reference notes.
- Word-based retrieval may struggle with unfamiliar terminology.
- The assistant does not provide real-time market data.
- Unsupported questions receive an insufficient-information response.
- Imported notes are stored locally in the user's browser.
- The application retrieves source passages rather than generating
  responses through a large language model.

### Evidence

- [Live Financial Analyst Assistant](https://angelobustamanteselfhost.com/portfolio/assistant.html)
- [Financial Analyst Assistant Code](https://github.com/ab2737/angelo-selfhost-cicd/blob/main/portfolio/assistant.html)
- [Assistant Commit History](https://github.com/ab2737/angelo-selfhost-cicd/commits/main/portfolio/assistant.html)
- [Source and Import Records](https://angelobustamanteselfhost.com/portfolio/assistant.html#sources)
- [Retrieval Checks](https://angelobustamanteselfhost.com/portfolio/assistant.html#checks)
- [GitHub Deployment Runs](https://github.com/ab2737/angelo-selfhost-cicd/actions)

## 3. Personal Contribution and Reflection

I developed and maintained my financial analyst portfolio and
retrieval assistant, conducted career research, documented my
projects, and incorporated peer feedback to improve usability.

I transformed the original Academic Assistant into a Financial
Analyst Assistant to better demonstrate my interests in financial
analysis, data retrieval, budgeting, and forecasting.

I used ChatGPT to assist with HTML development, JavaScript,
troubleshooting, and documentation. I reviewed and implemented
the changes through GitHub.

This project helped me understand the importance of reliable
financial sources, data accuracy, user feedback, transparent
citations, and evaluating application performance before release.

## Final Status

The portfolio and standalone Academic Assistant are available
through the hosted website. The project records, source code,
and evaluation tools are linked above.
