## Task 8: Cleaning a source of our project

**My pull request:** [#19 – Destatis VPI gesamt: download, cleaning, rules, README](https://github.com/Esmaa21/Data-Integration-3.3/pull/19)

**One of the pull requests I reviewed:** [#18 – Research question: media coverage and Wikipedia pageviews](https://github.com/Esmaa21/Data-Integration-3.3/pull/18)

I cleaned the Destatis consumer price index (table 61111-0002), which I download with a script through the GENESIS API. 

The cleaning script keeps the 108 monthly index values (2020 = 100) and drops the 216 rows with percentage changes. Of my seven rules, the one that compares columns fired: the year-on-year change I computed from the index did not match the rate published by Destatis for April 2022 (6.2% vs. 6.3%). The data were right and the rule was wrong: the index is published with only one decimal, and from these rounded values the change is (108.8 / 102.4 × 100) − 100 = 6.25%, exactly halfway between 6.2 and 6.3. Destatis itself notes small rounding differences when calculating with index series ([Erläuterungen, "Rechnen mit Indexreihen"](https://www.statistischebibliothek.de/mir/servlets/MCRFileNodeServlet/DEHeft_derivate_00051294/2170700191104.pdf)).

In my review of #18, I found that `shift(1)` skipped the gap in June 2025 and that the chart title was cut off; both were fixed before I approved.