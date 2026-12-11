## Task 7: Source Check
1. Main source: https://en.wikipedia.org/wiki/List_of_highest-grossing_concert_tours

We will use nine tables from this source, covering the concert tours of our five selected artists.

Data used: Concert date, city, and country, taken from the tour date tables (9 in total). This data will be used to calculate the number of concerts held in Germany each month.

2. Data ladder: To be added
3. robots.txt (checked 2026-12-11 08:41):\
For `User-agent: *`, the paths `/w/` and `/api/` are disallowed, so `can_fetch()` returned `False` for `/w/api.php` and `/api/rest_v1/...`. 

For the article path `/wiki/List_of_highest-grossing_concert_tours`, `can_fetch()` returned `True`. 

The file has no rule `Disallow: /wiki/` for the whole path (checked with a search of the file text: empty list); the `Disallow: /wiki/...` rules I saw cover only special and administrative pages. 

No Crawl-delay is set (`None`).

4. Terms of use and login:
  - **Terms of use:** The page footer states that the text is available under CC BY-SA 4.0; "additional terms may apply". The Terms of Use allow reuse if the licence is followed: credit the authors (link or URL to the page, a link to a stable free copy, or a list of authors), mark changes, and license modified text under CC BY-SA 4.0 or later. The Robot Policy asks to read articles via `/wiki/Article_name` URLs without query parameters, to honour `robots.txt`, to send a descriptive User-Agent with contact data, to respect 429 / `Retry-After`, and recommends dumps for large volumes.

  - **Login / paywall / CAPTCHA:** None. In a private window the page opened freely without login, paywall or CAPTCHA.
5. Personal data: To be added
6. Technique: To be added
7. Effort: To be added
8. Verdict: To be added