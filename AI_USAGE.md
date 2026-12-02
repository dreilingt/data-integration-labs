## November 2026, Lab 2, Task 1-3
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts** (summarised): Provide lists of commands to answer questions (Tasks 1 and 3) and guide me through completing the tasks step by step, asking guiding questions and waiting for me to provide the outputs from my terminal.\
**Accepted:** A list of necessary commands adapted to my file locations.\
**How I checked:** I executed all commands myself in my terminal. Task 2 is not fully done yet.

## 11.11.2026 Lab 2, Task 4
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts** (summarised):
1. Work through Task 4 step by step with explanations (I attached the lecture slides and the task text).
2. How to get a download URL for the Genesis table (I pasted the page URL and the "Copy as cURL" output from the browser).
3. Pasted the output of each step and asked what to do next; asked how to stop a looping script.

**Accepted:** The script structure: shebang and comments, two variables, `mkdir -p`, `curl -fL -o ... || exit 1`, `>>` into SOURCES.txt, and the "first look" commands (`ls -lh`, `file`, `wc -l`, `head`, `tr`); the download URL and the licence (dl-zero-2-0).\
**Changed:** I built the script step by step in VS Code. At the end I switched the dataset from Destatis CPI to the Cologne bike counts. Claude only listed the options from the task; the decision was mine. Reason: I could not get URL of the "Download" process.\
**Rejected or wrong:** I did not use the Genesis POST request in the script.\
**How I checked:** Ran the script: 1864 bytes, which matches the 1.82 KB on the dataset page.

## 12.11.2026 Lab 2, Task 5
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts** (summarised): Check my explanations of the ten commands; then, for each command, explain how to test it in the sandbox where necessary. Also, review my own wording and suggest improvements.\
**Accepted:** The decisions and replacement commands for *reject* and *approve with a change*.\
**Changed:** I further edited the "What it does" and "Why" columns trying to keep them informative, but not too long.\
**Rejected:** Commands 6-10 were not run in the terminal, I made my decisions based on the documentation and [Explainshell](https://explainshell.com).\
**How I checked:** By running commands in my terminal or checking their explanations using Explainshell and the `--help` option in the terminal (e.g. `chmod --help`).

## 12.11.2026 - 17.11.2026 Lab 3, Task 1-7
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts** (summarised): for each task I pasted the task text and my command outputs, and worked step by step. I also asked Claude to check my Task 1 predictions, explain commands and Git's output, and suggest wording for my answers.\
**Output:** the commands for each step and their explanations, and corrected wording (Task 1-7).\
**Accepted:** explanations, commands and drafts of my markdown-files.\
**Changed / rejected:** the final wording of my answers are written by myself. Additionally, I replaced a long shell loop by two simple `git show ... | sed -n 2p` commands.\
**Checked:** every hash, count and date comes from my own command output.

## 23.11.2026 Lab 4, Task 1

### 1. Tool and model: GitHub Copilot in VS Code (Copilot Fusion GPT 5.6 Luna)
**How I used it:** According to the Task 1 guide. Prompts, decisions etc. were based on it.

### 2. Tool and model: Claude (Anthropic), Claude Sonnet 5.5.
**Prompts** (summarised): General questions about the interface, how to work with `settings.json`, and for a draft of the `setup.md` table.\
**Accepted:** The Git and VS Code commands, as well as the structure of the `setup.md` table.\
**Changed / rejected:** My own answers were retained. Claude only suggested wording improvements. I edited its suggestions to keep the text concise but informative.\
**Checked:** I ran every command myself and looked at the results.

## 23.11.2026 - 28.11.2026 Lab 4, Task 2-7
Available in the shared [co2-pipeline](https://github.com/dreilingt/co2-pipeline.git) repository in [AI_USAGE.md](https://github.com/dreilingt/co2-pipeline/blob/main/AI_USAGE.md)

## 28.11.2026 Lab 4, Task 8
Available in [our team's repository](https://github.com/Esmaa21/Data-Integration-3.3.git) in [AI_USAGE.md](https://github.com/Esmaa21/Data-Integration-3.3/blob/main/AI_USAGE.md)

## 30.11.2026 Lab 5, Task 1
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts:** "Check the info I found after inspecting the page and create a structured text based on it, in Markdown"; "How to add date of my check in the code"\
**Output:** Markdown answers for Task 1.\
**Accepted:** structure of the Markdown answers (selector table, URL pattern); `can_fetch()` with a scraper name.\
**Changed:** kept the slide code (requests.get, no Session) and my own scraper name "DIS-TH-KOELN"; found selectors and URL pattern myself in DevTools.\
**Rejected:** a Session-based version for robots.txt\
**Checked:** `can_fetch()` gave True for `/pages/forms/` and False for `/lessons/`; `Crawl-delay` is None; compared with the robots.txt text in the browser.

## 30.11.2026 Lab 5, Task 2
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompt:** "Help me write step-by-step `fetch()` with Session, `get_page(n)` with a cache in data/raw/, and pagination that finds the number of pages by itself."\
**Output:** `fetch()`, `get_page()`, request counter, `find_n_pages()`, page loop.\
**Accepted:** `get_page()` with cache and sleep(1-3 s) only after a download; the request counter.\
**Changed/rejected:** the slide loop `range(1, 4)` with `per_page`, because the page count is hard-coded and the lab requires finding it automatically.\
**Checked:** 24 pages found automatically; second run: 0 from server, 24 from cache; 24 files in data/raw/.

## 30.11.2026 Lab 5, Task 3
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts:** (summarised): Help me write `parse_page(html)` with Beautiful Soup, explaining each step.\
**Output:** `parse_page()`, code to build the DataFrame.\
**Accepted:** header from <th>, rows from tr.team, empty cells kept empty.\
**Changed/rejected:** the expected row count of 600 suggested by the agent (wrong, last page is not full).\
**Checked:** 9 column names match the page; rows per page [25 x 23, 7] = 582

## 30.11.2026 - 01.12.2026 Lab 5, Task 4
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts:** (summarised): Help me write assert checks (explaining the concept); check my notes with the results and make a Markdown file based on them.\
**Output:** assert checks 1-4 + missing-value check, "Data origin" text.\
**Accepted:** all assert checks after running them manually, "Data origin" text.\
**Checked:** all asserts passed; 3 random rows compared with the website - all match; OT Losses empty in 224 of 224 rows for 1990-1998; read the site's FAQ in the browser for "Data origin" text.

## 01.12.2026 - 02.12.2026 Lab 5, Task 5
**Tool and model:** Claude (Anthropic), Claude Sonnet 5.5.\
**Prompts:** "Help me answer the questions using pandas: most wins in 1990/2000/2010, number of teams in 1991/2001/2011. I am thinking of using `nlargest()` and `value_counts()`".\
**Output:** filtering with nlargest(), alternatives for counting rows.\
**Accepted:** boolean indexing and `nlargest(3, "Wins")` to spot ties.\
**Changed:** wrote my own code without a loop and decided to use `value_counts()` despite other options (`len()`, `groupby("Year").size()`).\
**Rejected:** the loop version of the first code.\
**Checked:** manually checked on the website.

## 02.12.2026 Lab 5 Task 1–6
**Tool and model:** ChatGPT (OpenAI), GPT-6.\
**Prompts:** (summarised): Explain how to scrape Oscar-winning films from the website using my code draft I have already prepared.\ 
**Output:** explanations and Python code for the task.\
**Accepted:** explanations and the final version of the code.\
**Changed/rejected:** I corrected column names in the code to match the actual JSON data (`title`, `year`, `awards`, `nominations`, `best_picture`).\
**Checked:** I inspected the AJAX request in browser DevTools, checked the number of films, verified the cache behavior and compared the results with the website.