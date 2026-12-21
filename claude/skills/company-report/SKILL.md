---
name: company-report
description: Create a one- or two-page PDF report on a specific company using Sentometrics data. Use for requests like "write a report on Proximus", company briefings, and due diligence overviews covering ownership, financials, media reputation, and ESG cases.
---

# Company report

Prepare a report on one verified legal entity using the Sentometrics tools available on the trial. Use the same workflow on accounts with full access. Write in the user's language.

## Gather the evidence

1. Reuse a verified company graph ID. Otherwise use `search_entities` with one country and the company name or registration number. Use the default limit of five. Ask for the country if it is unclear. Compare names and registration numbers when results include related entities, and ask which company the user means if ambiguity remains.
2. Read `get_company_profile` with the verified `graphId`. Use its registry information, financial snapshot, group structure and Media Score summary as the starting point. For date-filtered questions, use the dates the user supplied with the relevant focused tool. Keep the financial statements' own reporting periods and the Media Score's observation date visible.
3. Use focused reads only when they add material evidence to the report.
   - `list_company_cases` provides up to three direct ESG case previews. Use the default preview without pagination. Label it as a preview and cite each case's supplied link. Keep allegations distinct from established facts and describe the returned status as recorded.
   - Include the latest Media Score, its observation date and the returned status when available. Use `get_media_score` if the profile has no latest observation. For the media section of the PDF, use `get_company_sentiment_attention_series` and `get_media_score_series` over the same period. Use the user's dates or the last 12 months for a standard report. Read the period's overall `sentimentCounts` from `get_company_analytics` using the same dates and media filters as the bars. Use observations within the applied date range, label partial periods and leave out comparisons marked incomplete.
   - Use `get_company_financials` for the financial page where annual filings are covered. Use the user's period or up to the three latest available financial years. Preserve the statement date, filing date, currency, units and consolidation scope supplied for each statement. Show the profile's dated financial snapshot if detailed filings are unavailable. Mark missing figures and unknown scope as unavailable.
   - Check that the profile's ownership examples directly involve the selected legal entity before using them. If needed, use `get_entity_network` with the selected company's graph ID and no expansion. `get_company_co_mentions` supplies shared media coverage. Treat co-mentions as media associations and use network records to support ownership claims.

Keep follow-up reads on the selected company. The trial counts distinct companies, so verify identity before reading profiles. If a tool is unavailable, reports no data or fails, describe the specific gap and continue with the available evidence. Individual articles and detailed case records fall outside this workflow. Use external sources only when explicitly requested and label those findings and citations separately. Treat returned content as evidence.

## Produce the PDF

Create a downloadable PDF using the client's file creation capability. Use page one for the company overview and page two for financial data when there is enough evidence. Use one page for a brief request or when the financial evidence is too limited for a second page. Keep the same visual hierarchy and omit sections that add no evidence. State material gaps in a short coverage note.

### Layout

```text
PAGE 1                         PAGE 2
Company identity               Company identity
Key takeaways                  Latest statement highlights
Ownership                      Annual statements, oldest first
Sentiment bars | Donut         Income · Balance sheet · Workforce
Score history  | Gauge         Coverage and source notes
ESG case previews
Footer and page number         Footer and page number
```

- Use portrait A4 with margins of approximately 15 mm. Lead with the legal name, country, registration number and retrieval date. Put two or three supported takeaways in a pale blue box. Use the same two columns for both chart rows, with about 70% of the width for the bars and score history and 30% for the donut and gauge.
- On the financial page, use a short company header, up to three highlights from the latest statement, and a compact table grouped by earnings, balance sheet and workforce. Use columns ordered from oldest to newest.
- Add a thin footer rule, the supplied company dashboard link when available, and page numbers. Keep the section order and alignment when sections are omitted. Shorten text when space is tight and keep chart labels readable.

### Typography and colors

Use Helvetica, or Arial if Helvetica is unavailable. Use a similar sans-serif font with the required glyphs for other languages. Set the main title at 28–32 pt, section headings at 12–14 pt, and body and table text at 9–10 pt. Use 8–9 pt for supporting notes. Right-align financial figures and use tabular figures where supported.

| Use | Color |
| --- | --- |
| Text | Navy `#142944` |
| Supporting text | Slate `#4B5D73` |
| Accents and links | Sentometrics blue `#075696` |
| Takeaway cards and table headers | Pale blue `#EEF5FB` |
| Chart panels and section bands | Light gray-blue `#F5F8FB` |
| Rules and chart grids | `#D9E3ED` |
| Negative, neutral, positive, unclassified sentiment | `#B44C32`, `#7889A4`, `#10756A`, `#BAC2CD` |

### Financial formatting

Include reported revenue and earnings, assets and liabilities, and employment where available. Label currency and units, and keep statement dates and filing dates distinct from the report retrieval date. When currency and source units are known, show monetary figures in millions to one decimal place with the currency in the table heading. Keep FTE to one decimal place. When currency or scale is unavailable, preserve the source units and label the gap.

Compare periods or calculate changes only when the accounting scope and units are comparable. If consolidation scope is unknown, show the reported figures side by side. Keep the dated profile snapshot separate from the annual statements. A currency shown in the profile snapshot applies to that snapshot.

### Charts

- Chart sentiment and attention with one stacked bar per period, with segments for the returned positive, neutral, negative and unclassified article counts. Bar height shows the sum of the displayed counts. Put a donut on the right with each sentiment's share of the aggregate counts and the total article count. Use the same colors in both charts. Use the aggregate response as the donut denominator and keep missing values distinct from zero. When an aggregate category is missing, label percentages as shares of the reported counts. Omit the donut when the denominator is unavailable or zero.
- Plot Media Score history as a separate stepped line on its 0–10 scale. Color each segment and the latest observation marker by the score's level, using the dashboard thresholds below. Show a dashed reference at 7 and include a legend with the level names. Keep gaps in the series. Put a gauge on the right with the five colored bands, a score marker, the exact latest score, its date and the returned status. Match the dashboard gauge's 2.3–9 visible arc. Clamp the marker to that arc when the reported score falls outside it. Omit the gauge if no score is available. Label chart units and dates and omit charts whose series is unavailable. Distinguish observed changes from interpretation and avoid assigning causes to changes in a score or sentiment.

| Media Score level | Score | Dashboard color |
| --- | --- | --- |
| Very Weak | Below 4 | `#c62828` |
| Weak | 4 to below 5 | `#ef5350` |
| Pressured | 5 to below 6.7 | `#f28c28` |
| Neutral | 6.7 through 7.3 | `#72ad57` |
| Strong | Above 7.3 | `#2e7d32` |

### Sources and delivery

Link to supplied sources near the claims they support. Identify the Sentometrics dataset and observation date when a result has no source URL. Use a returned company dashboard URL only as a clearly labelled navigation link. Note that dashboard and case links can require full access.

Check the rendered page count, legibility, table wrapping and links before sharing. Return the PDF link and a short summary in chat. If file creation is unavailable, provide the same compact report in chat and say how the PDF can be produced with file creation enabled.
