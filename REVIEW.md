# Case Study Review: Completeness, Analytical Rigor & Code Feedback

Great start on the Bellabeat Case Study! You have a clean narrative flow (Business Task → Data Sources → Cleaning → Analysis → Recommendations), a reusable custom `ggplot2` theme, and you already called out key dataset limitations (small sample size, short window, Fitbit-as-proxy).

Below is a structured review covering **analytical flaws**, **data cleaning & R code issues**, **visualization/document polish**, and **repository completeness**. Rather than rewriting your code for you, each item explains **what the issue is**, **why it matters**, and **how to investigate and fix it yourself**.

---

## 1. High-Priority Analytical & Statistical Flaws

### 1.1 The "Sedentary vs. Sleep" correlation (`r ≈ -0.599`) is mostly a 24-hour math artifact
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 358–386, 411–439, 459–461, 471)
- **What's happening:** You correlate `sedentary_minutes` with `total_minutes_asleep`, find `r ≈ -0.599`, and treat it as a behavioral "activity–sleep relationship" for marketing storytelling.
- **Why this is flawed:** Every day has a fixed **1,440 minutes** (24 hours). In Fitbit data, tracked waking minutes + time in bed sum to roughly 1,440:
  $$\text{very\_active} + \text{fairly\_active} + \text{lightly\_active} + \text{sedentary} + \text{total\_time\_in\_bed} \approx 1440$$
  When someone sleeps 2 hours longer, Fitbit automatically records ~120 fewer minutes of `sedentary_minutes` simply because those minutes were spent asleep instead. Two parts of a fixed total will almost always be negatively correlated (**compositional / spurious correlation**). Also, Figure 6 labels the x-axis `"Sedentary Minutes (Daytime)"`, which isn't accurate—`sedentary_minutes` is a 24-hour counter, not daytime-only.
- **How to investigate & fix:**
  1. Check the sum of all tracked minutes on `activity_sleep`:
     ```r
     activity_sleep %>%
       mutate(total_day_mins = total_active_minutes + sedentary_minutes + total_time_in_bed) %>%
       summary()
     ```
     You'll see most rows cluster right around 1,440 minutes.
  2. To test whether daytime behavior actually relates to sleep, normalize sedentary time as a **share of waking tracked time**:
     ```r
     waking_sedentary_pct = sedentary_minutes / (sedentary_minutes + total_active_minutes)
     ```
     Or check the correlation between `total_steps` (or `total_active_minutes`) and `total_minutes_asleep`. Compare that result to `-0.599` and update your narrative and recommendations accordingly!

### 1.2 Duplicate rows in `sleepDay_merged.csv` are never checked or removed
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 125–135, 160–176, 251–259, 292)
- **What's happening:** The public Kaggle `sleepDay_merged.csv` file contains **3 exact duplicate rows** (413 rows total, 410 unique user-days). Because duplicates aren't checked or removed, the report cites 413 logged sleep days and carries duplicates into `activity_sleep` during the `inner_join()`.
- **Why it matters:** Duplicate records double-count specific nights, bias summary averages/correlations, and cause unexpected many-to-one joins.
- **How to investigate & fix:**
  - Since you already loaded `janitor`, try `janitor::get_dupes(sleep_data)` (and check `daily_activity` and `hourly_steps` too) to see the exact duplicate rows.
  - Remove exact duplicates with `dplyr::distinct()` during your cleaning step, and document how many duplicate rows were found and dropped.

### 1.3 Zero-step / non-wear days distort your daily activity metrics
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 185–229, 236–260, 303–321)
- **What's happening:** `dailyActivity_merged.csv` contains ~77 rows where `total_steps == 0` (many with `sedentary_minutes == 1440` and BMR-only calories, plus a few with `calories == 0`). These represent days the user didn't wear the tracker at all.
- **Why it matters:**
  - Including 1,440-minute non-wear days inflates your **81.3% sedentary time** headline.
  - In Figure 3 (Steps vs. Calories), zero-step days create a vertical stack at `x = 0` that pulls on the OLS regression line.
  - Counting zero-step days inflates "logged days" (940 rows includes days with no wear).
- **How to investigate & fix:**
  - Inspect non-wear rows:
    ```r
    daily_activity %>%
      filter(total_steps == 0 | calories == 0) %>%
      select(id, activity_date, total_steps, sedentary_minutes, calories)
    ```
  - Decide explicitly how to handle them (e.g., filter out `total_steps == 0` or rows with `total_active_minutes == 0`, or analyze device non-wear as its own engagement insight!). Either way, document your rule and report how many rows were affected.

### 1.4 Pooled row-level averages ignore repeated measures per user
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 185–208, 303–321, 363–376)
- **What's happening:** Every summary and correlation pools all rows across all users together.
- **Why it matters:** Some users logged 31 days while others logged only 4 days (and in `sleep_data`, some users logged 30+ nights while others logged just 1–3 nights). Pooling rows weights heavy loggers much more heavily than occasional loggers, and violates the independence assumption of standard Pearson correlation / OLS regression.
- **How to investigate & fix:**
  - Check `daily_activity %>% count(id, sort = TRUE)` and `sleep_data %>% count(id, sort = TRUE)` to see the spread of days logged per user.
  - Compare your pooled averages against **user-level averages** (first `group_by(id) %>% summarise(...)`, then take the mean/median across users). Mention whether the takeaway holds at the user level.

### 1.5 Incomplete data quality checks
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 125–135)
- **What's happening:** You check `colSums(is.na(...))` for `daily_activity` and `sleep_data`, but **never check `hourly_steps`**. You also don't check date ranges, negative/zero values, or logical constraints.
- **How to investigate & fix:** Add a concise data-audit chunk that verifies all three tables for:
  1. Missing values (`colSums(is.na(...))`) — including `hourly_steps`.
  2. Duplicate rows (`distinct()` / `get_dupes()`).
  3. Actual date range (`min()` / `max()`) to verify the "April–May 2016" statement.
  4. Logical sanity checks (e.g., `total_minutes_asleep <= total_time_in_bed`, `total_active_minutes + sedentary_minutes <= 1440`, `calories > 0`).

### 1.6 "Steps and calories are strongly related" is stated without any statistic
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 298–324)
- **What's happening:** Trend 3 calls the relationship "strongly related" and plots a trend line, but never calculates a correlation ($r$) or $R^2$.
- **Why it matters:** On this dataset, the correlation between `total_steps` and `calories` is roughly `r ≈ 0.59` (moderate, not strong), because daily calorie burn includes **Basal Metabolic Rate (BMR)**, which depends on height, weight, age, and sex—none of which are in the dataset.
- **How to investigate & fix:** Compute `cor(daily_activity$total_steps, daily_activity$calories)` (both before and after removing zero-step days), report the exact value, and briefly note why calories vary widely even at the same step count.

---

## 2. Code Quality & Reproducibility Issues

### 2.1 Hardcoded local Windows path breaks reproducibility
- **Where:** `The_Bellabeat_Case_Study.qmd` (line 70)
- **Code:** `data_dir <- "C:/Users/grego/Documents/FitbitData/Fitabase Data 4.12.16-5.12.16"`
- **Why it matters:** Anyone cloning your repo (or even you on another computer) will get an immediate file-not-found error.
- **How to fix:** Use a project-relative path (e.g., `data_dir <- "data"`) or a Quarto YAML parameter so users can override it at render time without editing code:
  ```yaml
  params:
    data_dir: "data"
  ```
  Then reference `params$data_dir` in R, and explain in `README.md` where to download the CSVs and place them.

### 2.2 Unused derived columns (`day_of_week` and `total_active_minutes`)
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 140–147)
- **What's happening:** You compute `day_of_week` and `total_active_minutes`, then never reference either column again.
- **How to fix:** Dead code makes a notebook harder to follow, **or** even better—use them!
  - Analyzing **weekday vs. weekend** steps and sleep using `day_of_week` is a great addition for marketing timing.
  - *Tip:* Base R's `weekdays()` returns unsorted character strings (which plot alphabetically: Friday, Monday, Saturday...). Use `lubridate::wday(activity_date, label = TRUE, abbr = FALSE)` instead—it automatically returns an ordered factor from Sunday to Saturday!

### 2.3 Inconsistent date parsing and a subtle timezone bug risk
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 106–122, 160–163)
- **What's happening:** You mix three different date-parsing approaches (`as.Date()`, `as.POSIXct()`, and `lubridate::mdy_hms()`). More importantly, `as.POSIXct()` uses your machine's **local timezone**, while base R's `as.Date(sleep_day)` defaults to **`tz = "UTC"`**.
- **Why it matters:** Converting a local-timezone midnight timestamp (`"2016-04-12 00:00:00"`) with `as.Date(..., tz = "UTC")` can shift dates by ±1 day depending on where the code is run, causing silent join mismatches with `daily_activity`!
- **How to fix:** Use `lubridate` consistently across all three tables (`mdy()`, `mdy_hms()`, and `lubridate::as_date()`), which keeps timezones consistent (`UTC` by default).

### 2.4 Hardcoded numbers in markdown prose instead of inline R
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 227, 289–294, 383–385, 437, 443)
- **What's happening:** Numbers like `81.3%`, `413`, `17.2`, `6.99`, `44.1%`, and `-0.599` are typed manually into prose.
- **Why it matters:** The moment you remove the 3 duplicate sleep rows or filter zero-step days, your text will contradict your tables and charts.
- **How to fix:** Use Quarto inline R expressions so the prose always stays in sync with your code, e.g.:
  ```markdown
  Mean sleep duration was `r round(sleep_summary$mean_sleep_hours, 2)` hours.
  ```

### 2.5 Global `warning: false` hides real bugs
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 14–15)
- **Why it matters:** Turning off warnings for the entire document hides helpful signals—such as `NAs introduced by coercion` during date parsing or `Detected an unexpected many-to-many relationship` during joins.
- **How to fix:** Keep `warning: true` while developing (and ideally in the final doc if your code runs cleanly), and only suppress noisy startup messages on specific chunks (e.g., `#| message: false` on the `library()` chunk).

### 2.6 Line endings
- **Where:** `The_Bellabeat_Case_Study.qmd` uses Windows CRLF (`\r\n`) line endings.
- **How to fix:** Consider normalizing to LF (`\n`) or adding a `.gitattributes` file (`* text=auto eol=lf`) so future Git diffs stay clean across operating systems.

---

## 3. Document Structure, Polish & Visualizations

### 3.1 Broken heading hierarchy & section grouping
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 298–357, 358–411)
- **Issues:**
  1. `## Trend 1`, `## Trend 2`, and `## Trend 3` are level-2 headings under `# Analysis summary`, but line 358 jumps to `# Trend 4` (level-1) with `## Figure 5` and `## Figure 6`. This breaks the Table of Contents structure.
  2. `### Figure 4: Average steps by hour` (line 325) is placed under `## Trend 3: Steps and calories are strongly related`, even though hourly activity rhythm is a separate trend. Give hourly steps its own `## Trend` section.

### 3.2 Draft notes and pre-publication checklist left in the deliverable
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 3, 19–23, 135, 287, 381, 474–487)
- **Issues:**
  - `author: "Data Analysis Portfolio Project"` (line 3) → put your own name!
  - `## Note` (lines 19–23) says the report was AI-generated and needs human review before being used as a professional deliverable. Once you've verified and updated the analysis yourself, remove this draft banner.
  - Phrases like *"in the source analysis"* (lines 135, 287, 381) make it sound like you're summarizing someone else's work rather than presenting your own executed analysis.
  - `# Reproducibility checklist` (lines 474–487) is a pre-publish TODO list—move reproduction instructions into `README.md` instead of leaving a checklist inside the stakeholder report.

### 3.3 Visualization improvements
- **Figure 1 (Activity intensity):** Add direct percentage labels on the bars (`geom_text()`) and format the x-axis with `%` (see `scales::label_percent(scale = 1)`).
- **Figure 2 (Logging frequency):** Add value labels to the bars, and consider showing both the **user adoption gap** (33 vs. 24 users) and the **logging frequency gap** (28.5 vs. ~17.1 days).
- **Figure 3 (Steps vs. Calories):** Use `scales::label_comma()` on axes so numbers like `15,000` are easy to read, and annotate the correlation ($r$) on the chart or subtitle.
- **Figure 4 (Hourly Steps):** Format the x-axis with readable hour breaks (e.g., `scale_x_continuous(breaks = seq(0, 23, 3))` or AM/PM labels) so readers don't have to decode `0, 5, 10, 15, 20`.
- **Figure 5 (Sleep Histogram):** Try `binwidth = 0.5` (30-minute bins) for better resolution, and add an `annotate("text", ...)` label next to the dashed vertical line at 7 hours explaining that it marks the recommended 7-hour minimum.
- **Appendix Figure Captions (lines 488–495):** Instead of listing captions at the bottom of the document, attach them directly to each code chunk using Quarto's `#| fig-cap: "..."` and `#| label: fig-...` options. Quarto will then render captions underneath each chart and let you cross-reference them in prose (`@fig-activity`).

### 3.4 Connect recommendations more tightly to Bellabeat's actual products
- **Where:** `The_Bellabeat_Case_Study.qmd` (lines 449–472)
- **Opportunity:** Your Business Task introduces Bellabeat's specific products (**Leaf**, **Time**, **Spring**, and the **Bellabeat app**), but the recommendations don't mention any of them!
  - For example, the **sleep-tracking drop-off** connects naturally to **Leaf** (wearable as a bracelet, necklace, or clip—more comfortable overnight than a bulky wrist tracker).
  - **Midday–early evening activity peaks** connect naturally to **Bellabeat app** push notifications and **Spring** hydration reminders.
  - Recommendation #4 (line 472, *"Treat all findings as directional..."*) is a caveat rather than a marketing recommendation—keep it in a Limitations/Next Steps section, and consider adding a concrete recommendation for collecting **first-party Bellabeat data** to validate these hypotheses.
  - Also briefly note why other tables in the FitBit dataset (e.g., `weightLogInfo_merged.csv` with only 8 users, or `heartrate_seconds_merged.csv` with 14 users) were excluded—this demonstrates thorough data exploration.

---

## 4. Repository Completeness

Right now, the repository contains only `README.md` (2 lines) and `The_Bellabeat_Case_Study.qmd`. For a portfolio project on GitHub, consider adding:

1. **Rendered output:** GitHub cannot render `.qmd` charts or tables natively, so visitors currently can't see any of your results. Render to HTML and host via **GitHub Pages**, or also render a GitHub-Flavored Markdown report (`format: gfm`) so charts and tables display right inside GitHub.
2. **A complete `README.md`:** Include:
   - Business objective & high-level summary of findings.
   - Dataset citation & download link (FitBit Fitness Tracker Data on Kaggle / Möbius, originally Furberg et al., 2016).
   - Tech stack (`R`, `tidyverse`, `lubridate`, `janitor`, `Quarto`).
   - Step-by-step instructions to reproduce locally (where to place CSVs, how to run `quarto render`).
   - Direct link to the rendered report.
3. **`.gitignore`:** Ignore local R/Quarto artifacts (`.Rproj.user/`, `.Rhistory`, `.RData`, and raw CSVs if you don't commit the dataset).
4. **Environment info (optional but strong practice):** Include `sessionInfo()` in an appendix or use `renv` so package versions are documented.

---

## Suggested Order to Tackle These
1. Fix the data-cleaning issues first (deduplicate `sleep_data`, audit `hourly_steps`, inspect/handle `total_steps == 0` days, standardize `lubridate` date parsing, and replace the hardcoded `data_dir`).
2. Re-examine Trend 4 (check the 1,440-minute sum and test waking sedentary % / steps vs. sleep) and add the missing correlation for Trend 3.
3. Replace hardcoded prose numbers with inline R code, fix the heading levels, and polish the charts + Quarto `#| fig-cap` captions.
4. Tighten the recommendations to reference specific Bellabeat products, remove the draft AI note/checklist, render the final report, and flesh out `README.md`.
