# BU7154 Group 7 — Airbnb Analytics \| Cells 1–15 Handover

**Status snapshot:** 14 November 2026  
**Audience:** modelling lead (Cells 16–20), report authors, presentation team, and anyone reproducing the analysis  
**Status:** both city-level preparation pipelines have delivered model-ready datasets; **final regression, robustness, city-interaction tests and report conclusions are not included in this handover**.  
**Scope of this README:** evidence inspected in the shared Drive folders, the two submitted notebooks, the original project brief, the lecturer's guided notebook, and the project-report marking rubric. “Completed” here means the relevant output and executed notebook cells exist and pass their recorded checks, **not** that the full pipeline has been independently rerun from raw files.

> **Priority scope decision — confirm with the lecturer/project coordinator.** The uploaded original *Airbnb Project Brief* explicitly asks for **Dublin and another city**, while the current team deliverables cover **Austin and Barcelona**, with no Dublin dataset in the reviewed Cell 13–15 delivery. The team must document approval for the alternate city choice **or** decide whether Dublin must be added. Do not assume Austin \+ Barcelona meets that particular wording automatically. The team planning document also contains earlier references to Dublin, so update the final narrative consistently.

## 1\. Project question and evidence boundary

The business question is which host, listing and review features are **associated with the number of Airbnb reviews**, and whether patterns vary between the cities. `number_of_reviews` is a **proxy for bookings**, not observed bookings, occupancy, revenue or an experimentally identified causal effect. Listings with no reviews are real observations and must be retained in Model A / A+.

- **Main analytical approach:** Poisson versus Negative Binomial count regression, with standard errors clustered by `host_id` and reported incidence rate ratios (IRRs) and confidence intervals.  
- **Extensions:** Model A+ (pre-review / listing-side text and host attributes); Model B (reviewed listings only); log-linear OLS robustness; two-part hurdle specification; city interactions for cross-city comparison.  
- **Research basis:** Biswas et al. (2020), Sengupta et al. (2021), and the original *Airbnb Project Brief*. Use the Inside Airbnb Data Dictionary for raw variable definitions.

## 2\. Verified shared folders and delivery inventory

**Project root:** [Foundation Group Project](https://drive.google.com/drive/folders/1Zqbb_N3AmeUjX6rpX3zatom_KlCOzzOz)  
**This delivery root:** [Cell13-15\_Feature\_Engineering](https://drive.google.com/drive/folders/1rzzOZScLYM6FEg9jjWq38qvb-WItnOJg)  
**Upstream inputs:** [Austin — teammate's Cells 1–12](https://drive.google.com/drive/folders/13kDDbXDLuhwHWtMftn16EO4X3r7ihv4a); [Barcelona — teammate's Cells 1–12](https://drive.google.com/drive/folders/1Bn529DYvWhVVzVaq1QmX1xHZj5lNWdNp).

Verified contents of **Cell13-15\_Feature\_Engineering** at review time: **20 items** — two notebooks and two city folders containing nine output files each.

```
Cell13-15_Feature_Engineering/
├── Airbnb_Project_Austin.ipynb             # executed copy, Cells 1–15 included
├── Airbnb_Project_Barcelona.ipynb          # executed copy, Cells 1–15 included
├── Austin/
│   ├── Austin_features_text.csv.gz        # Cell 13 listing-level checkpoint
│   ├── Austin_cell14_comparison.csv        # 13-variable summary + chart screening
│   ├── Austin_cell14_tenure_details.csv    # three tenure-band records per feature
│   ├── Austin_text_comparison.png          # horizontal gap chart
│   ├── Austin_model_data.csv.gz            # USE THIS FOR MODELLING
│   ├── Austin_cell15_model_spec.json       # exact column lists and sample definitions
│   ├── Austin_cell15_scaling.csv           # city-specific means / SDs
│   ├── Austin_cell15_vif.csv               # model-by-model VIF diagnostics
│   └── Austin_cell15_correlations.csv      # pairs above |r| = 0.5
└── Barcelona/
    └── [the same nine filenames with Barcelona_ prefix]
```

**What to open first:** the relevant `*_cell15_model_spec.json` to obtain the predictor list, then `*_model_data.csv.gz` to fit models. The `.ipynb` notebooks explain the transformation and audit path. `*_features_text.csv.gz` is the intermediate output **before** Cell 15 standardisation/imputation, not the final modelling dataset. Do **not** fit to raw `listings.csv.gz` or join raw reviews again unless intentionally rebuilding upstream work.

**Input data remain in the upstream teammates' folders**: `*_features.csv.gz`, `*_reviews_clean.csv.gz`, `*_listing_level.csv.gz`, data logs, figures and the original notebooks. Nothing in this README requires moving or modifying those source files.

## 3\. Dataset and model readiness snapshot

The two source data logs both specify **Inside Airbnb snapshot: 2026-09-17**, seed `BU7154G07`; they record **Austin download: 2026-10-29** and **Barcelona download: 2026-11-08**. These are the *logged* source dates; preserve them alongside any actual `last_scraped` dates found in the listings file.

| Measure | Austin | Barcelona |
| :---- | ----: | ----: |
| Original listings (no subsampling needed) | 11,111 | 15,236 |
| Original review rows, source logs | 653,461 | 1,127,248 |
| Post-Cell-10 `features.csv.gz` columns | 107 | 107 |
| Final `model_data.csv.gz` rows | **11,111** | **15,236** |
| Final model-data columns, notebook export | **149** | **153** |
| Zero-review listings | 1,855 (16.70%) | 3,301 (21.67%) |
| Review-count mean | 58.81 | 73.99 |
| Review-count variance / mean | **202.45** | **264.07** |
| Missing observed nightly price | 1,106 (10.0%) | 2,626 (17.24%) |
| Model A eligible | 11,111 | 15,236 |
| Model A+ eligible | 11,111 | 15,236 |
| Reviewed listings | 9,256 | 11,935 |
| Model B common complete cases | **8,807** | **10,033** |

Count variances greatly exceed count means: this is strong **motivation to test a Negative Binomial**, but model choice still requires convergence checks, fit comparisons and zero-rate diagnostics. The two city files have different total column counts because their cleaning/metadata features differ. **Compare harmonised predictors, not every raw column.**

## 4\. Upstream Cells 1–12 — what was done and assessment

| Cells | Work completed / tangible evidence | Review and handover assessment |
| :---- | :---- | :---- |
| Settings, 1–4 | Loaded detailed `listings` and `reviews`; checked available fields and missingness. Source logs and notebook outputs exist. | **Established.** Both raw data pairs are represented. Crucially, `host_response_time`, `host_total_listings_count`, `instant_bookable`, and `host_since` are **100% missing** in both notebook audits; the code substitutes `hosts_time_as_host_years` and `host_listings_count` for the corresponding available concepts. **Do not claim the missing constructs were measured.** |
| 5–7 | Kept all listings (both cities within the 5k–50k suggested scale); seed and source/download dates logged; initial distributions and graphics produced. | **Good foundation.** Raw review counts in the logs are 653,461 and 1,127,248; no listing sampling was needed. Preserve snapshot dates and note reviews are long-tailed. |
| 8 & 8b | Cleaned comments, used language detection, retained `reviews_clean.csv.gz`; Barcelona additionally created a translated non-English sample. | **Useful but imperfect language coverage.** Barcelona's translated sample covers **1,971 successfully translated comments** (29 failed from an attempted 2,000); it is **not** a complete translation of every non-English review. English-only VADER indicators therefore have coverage and selection limits. |
| 9 | Grouped review records by `listing_id`, calculated review count / average words / non-English share, and **left-joined** onto listings. | **Strong recorded integrity check:** `comments_count` matches `number_of_reviews` for **100%** of listings in each city. The left join retains zero-review listings. |
| 10 | Created the basic modelling variables: host, accommodation, amenities, prices, review spread, scores, English review sentiment; saved `Austin_features.csv.gz` and `Barcelona_features.csv.gz`. | **Usable for modelling.** Both have 107 columns. Missing price is median-filled with a separate `price_missing` flag; priced observations were winsorised. Price medians used in Cell 10: Austin \~230.0, Barcelona \~190.7. Clarify these are transformed/current-listing values, not actual booking prices. |
| 11 | Compared price-missing and priced listings using availability, review counts and room mix. | **Important quality finding:** missing-price listings differ from priced listings; median reviews are 6 versus 20 in Austin, 3 versus 20 in Barcelona. Do not assert price is missing completely at random. |
| 12 | Initial descriptive panels for Superhost, amenities, price and host tenure; plots saved in upstream folders. | **Descriptive EDA completed.** The comparisons are unadjusted and are **not** regression evidence or causal estimates. |

**Upstream caveat:** the Barcelona teammate's notebook also contains translation-sensitivity explorations (Cells 10b–10d). A Negative Binomial attempt in one exploratory routine generated warnings and fell back to OLS. **These are not a successful substitute for the formal, still-pending Cell 16 count-model fit.** The original notebooks contain user-specific Drive paths and some leftover text saying “Dublin”; rerun them on a new account only after fixing paths/labels and checking dependencies.

## 5\. Cells 13–15 — text-feature engineer's completed work and assessment

### Cell 13: text, profile, local price and review variables

- **13A — Description:** cleaned HTML, scored English-language descriptions using log word count, LIX readability, a fixed dictionary of promotional terms per 100 words, and VADER positive/negative component scores. `no_description` flags no valid host description; `desc_unscored` flags an extant description that was not scored. Original descriptions were preserved in the underlying working data.  
- **Barcelona-specific:** 532 Airbnb-host legal-disclosure templates were flagged (`legal_disclosure`); 39 additional registration-only text entries were excluded; 7 mixed registration/real-description entries were retained. Final Barcelona counts: **639 no valid description**, **157 present but unscored**, giving **796 missing English description scores**. Austin: **11 missing descriptions**, **129 present but unscored**, giving **140 missing English description scores**. Automatic language classification is imperfect for short text.  
- **13B — Host profile:** binary `profile_pic`, `identity_verified`, `host_about` (host biography present). Original biography kept as `host_about_raw` in the working data.  
- **13C — Relative price:** `price_vs_area = ln(clean_price_w) − neighbourhood median[ln(clean_price_w)]`, computed on positive observed prices. Availability: **10,005 Austin** and **12,610 Barcelona**; other rows retain missing original values.  
- **13D — Reviews:** `review_neg` \= mean VADER **negative component** among available English comments for that listing; `mentions_host` \= share of text reviews with an eligible recorded host first-token match. The latter is an **exploratory string match, not a measured service quality score**. No full-coverage translation was performed. The recorded check verified computed English comment counts against Cell 10 in each city.  
- **13E — audits/checkpoint:** inspected promotional-word examples, language classifications and host-name matches, and checked missingness and unique IDs. Result saved as `*_features_text.csv.gz`.

| Text-review availability | Austin | Barcelona |
| :---- | ----: | ----: |
| `review_neg` non-missing | 9,212 | 11,164 |
| `mentions_host` non-missing | 8,845 | 10,751 |
| `review_neg` mean, listing-level | 0.0116 | 0.0190 |
| `mentions_host` mean, listing-level | 0.3076 | 0.2250 |

**Assessment:** feature construction, identity and missingness checks are recorded as passed; documentation is sufficient to reproduce the designed method using the notebooks. Nonetheless, the dictionary, VADER, short-text language detection, legal-template rules and brand-like host names introduce *measurement error*. The results were not independently revalidated with a labelled human benchmark. `review_neg` and `mentions_host` arise **after reviews exist**, so they belong to reviewed-listing analysis rather than a pre-booking causal predictor set.

### Cell 14: host-tenure-stratified descriptive comparisons

For each variable, split binary 1/0 groups, or continuous above-median versus at/below-median groups **within three host-tenure bands**; compute the difference in mean `log(1 + number_of_reviews)` (High − Low) for each band and average across the three bands. Graph \[H\] literature-based vs \[E\] exploratory features. A project-added visual screening rule requires **all three bands and at least 20 observations in every compared sub-group**; this **is not** a lecturer-specified p-value threshold.

| Summary | Austin | Barcelona |
| :---- | ----: | ----: |
| Features evaluated | 13 | 13 |
| In main figure | 9 | 11 |
| Excluded from figure | 4 | 2 |
| Largest eligible positive gap | `review_neg` \+0.462 | `price_vs_area` \+0.848 |
| Other noteworthy gap | `log_desc_words` \+0.456 | `mentions_host` \+0.346 |
| Specific figure exclusions | `profile_pic`, `identity_verified`, `no_description` (tiny groups); `legal_disclosure` (no variation) | `identity_verified` (tiny group); `profile_pic` (incomplete bands) |

**Assessment:** the comparison mechanics and chart screening are consistently implemented. **Do not treat gap rankings as adjusted regression results, statistical significance or recommendations to raise negativity or price.** In particular, more reviews can affect review-derived text measures (reverse timing/selection). Report changes should come after Cells 16–20.

### Cell 15: model-ready data and predictor diagnostics

- Median-filled four description-score variables **into new `_filled` columns**: 140 rows per variable in Austin; 796 per variable in Barcelona. Missing description flags were preserved. `price_vs_area_filled = 0` is only the alternative specification's neutral/missing placeholder, to be used **with** `price_missing`; the original relative-price column remains missing where unobserved.  
- Generated **20 `_z` continuous columns** using city-specific mean and population SD; binary indicators remained 0/1. Reviewed-listing reference rows were used for guest-side scaling.  
- Checked predictor correlation pairs above `|r| > 0.5`, plus VIFs (threshold **5**) with an intercept. Model A and A+ use all listings; Model B specifications have common complete-case samples of 8,807 / 10,033.  
- Harmonised **Model B Primary** across cities: communication \+ cleanliness scores, **without overall rating**. **Model B Alternative**: overall rating **instead of** those two sub-scores. Barcelona additionally documents a Model B Full diagnostic. The two harmonised versions deliberately use the same complete-case sample within each city.

| Maximum VIF | Austin | Barcelona |
| :---- | ----: | ----: |
| Model A | 1.866 | 1.954 |
| Model A+ | 2.052 | 3.200 |
| Model B Full (diagnostic) | 5.816 | 4.846 |
| Model B Primary | **2.468** | **2.079** |
| Model B Alternative | **2.216** | **2.112** |

**Assessment:** final exported model-data files and model specifications exist, and their notebook checks confirm 11,111/15,236 unique listing rows. No primary/alternative predictor set breaches the VIF \> 5 screening limit. **VIF \< 5 does not prove coefficient significance, unbiasedness, model fit or Negative Binomial convergence.** Do not automatically include both `legal_disclosure` and `no_description` in an extended main model: in Barcelona they correlate **0.9091**. The actual main Model A+ specifications exclude `legal_disclosure` and retain `no_description` plus `desc_unscored`.

## 6\. Model specification and reproducible starting point

Both `*_cell15_model_spec.json` files record the **exact predictor names**. Their JSON structures differ slightly: **Austin** stores `Model_A`, `Model_A_plus`, etc. at top level as objects with `predictors`; **Barcelona** stores them in `models` as arrays. **Do not assume the JSON layout is identical.** The key harmonised models are:

- **Model A (8):** `superhost`, `host_years_z`, `log_host_listings_z`, `accommodates_z`, `n_amenities_z`, `entire_home`, `log_price_z`, `price_missing`.  
- **Model A+ (18):** the 8 core variables plus `log_desc_words_z`, `desc_lix_z`, `promo_rate_z`, `desc_pos_z`, `desc_neg_z`, `no_description`, `profile_pic`, `identity_verified`, `host_about`, `desc_unscored`.  
- **Model B Primary (16):** the core 8 plus `review_scores_communication_z`, `review_scores_cleanliness_z`, `share_positive_z`, `avg_words_z`, `share_non_en_z`, `log_spread_z`, `review_neg_z`, `mentions_host_z`.  
- **Model B Alternative (15):** replace communication/cleanliness by `review_scores_rating_z` and retain the other guest variables.  
- **Relative-price robustness:** replace `log_price_z` by `price_vs_area_z`, **retaining `price_missing`**.

**Minimal example: load verified model files in a fresh Colab session without relying on any student's `MyDrive` path:**

```py
from google.colab import auth
from google.auth import default
from googleapiclient.discovery import build
from googleapiclient.http import MediaIoBaseDownload
import io, pandas as pd

auth.authenticate_user()  # log in with an account allowed to read shared folders
creds, _ = default()
drive_api = build("drive", "v3", credentials=creds)

MODEL_FILE_IDS = {
    "Austin": "1wt96pHpiztPAW5rYEglw7vwxQ4FgL_GV",
    "Barcelona": "134f5QW8XPT2fpUyOK58L0HUYYBhCKuO3",
}

def load_model(city):
    request = drive_api.files().get_media(fileId=MODEL_FILE_IDS[city])
    buffer = io.BytesIO()
    downloader = MediaIoBaseDownload(buffer, request)
    finished = False
    while not finished:
        _, finished = downloader.next_chunk()
    buffer.seek(0)
    df = pd.read_csv(buffer, compression="gzip", low_memory=False)
    expected = {"Austin": 11111, "Barcelona": 15236}[city]
    assert len(df) == expected and df["id"].is_unique
    return df

austin = load_model("Austin")
barcelona = load_model("Barcelona")
print(austin.shape, barcelona.shape)
```

The Drive preview may label these `.csv.gz` uploads as `text/csv`; the **file extension/content is gzip-compressed**, so read them with pandas using `compression="gzip"` when loading from an in-memory stream. Access to shared Drive is still required; a Colab notebook being visible does not grant raw-file access to every account.

To load the different JSON layouts:

```py
# a_spec = json.load(open("Austin_cell15_model_spec.json"))
# b_spec = json.load(open("Barcelona_cell15_model_spec.json"))
# model_a_cols = a_spec["Model_A"]["predictors"]
# model_b_cols = b_spec["models"]["Model_A"]
```

**Do not execute the notebook's old Settings → Run all without inspection.** Those early cells still contain original owners' absolute paths (`/content/drive/MyDrive/...`), and the Barcelona notebook contains legacy references to Dublin in its Markdown/output labels. For modelling, prefer direct loading of `*_model_data.csv.gz`. A kernel restart clears variables such as `F13`, `F15` and `model_b_primary_cols`, even though notebook output text remains visible. Large text re-scoring is unnecessary when the checkpoint is available.

## 7\. Next member's tasks — Cells 16–20 and cross-city integration

1. **Resolve city-scope issue first** (Dublin requirement/approval); agree on final comparison and report framing before adding new analyses.  
2. **Cell 16 / Model A:** fit Poisson and Negative Binomial to `number_of_reviews` with the same core predictors and `host_id`\-clustered standard errors. Check NB convergence/dispersion `alpha`, AIC, BIC, log-likelihood, IRRs \+ 95% CIs, and predicted zero fractions versus observed zero fractions. Compare on identical rows.  
3. **Cell 17 / Model A+:** fit the same count-model family on the same all-listing sample, compare AIC with Model A, and assess whether description/profile features add meaningful explanatory performance. Avoid unsupported causal recommendations.  
4. **Cell 18 / Model B:** reviewed listings only. Apply the **common sample** and harmonised Primary/Alternative predictor sets; optionally retain Barcelona Full as a diagnostic. Repeat without `log_spread_z`, which is strongly related to how long reviews have accumulated. Report sample-selection limitations and non-convergence if any.  
5. **Cell 19 / robustness:** clustered-error OLS of `log1p(number_of_reviews)` with Model A predictors; compare signs and supported findings with NB, not untransformed OLS coefficients directly against IRRs.  
6. **Cell 20 / hurdle:** separate `any_review` logit (all listings) from a zero-truncated count model among reviewed listings; use clustered uncertainty where supported and verify fitting/convergence. Odds ratios (logit) and IRRs (count component) answer different questions.  
7. **Cross-city extension:** add a `city` indicator to Austin if needed, choose harmonised columns, pool as appropriate, and test city-by-predictor interactions. **City-specific z-scoring means a one-SD change is not the same raw increment across cities**; interpret pooled coefficients carefully or use pooled/common scaling in a dedicated sensitivity analysis.  
8. **Write/report/presentation:** connect model findings to cited literature, business actions, uncertainty, data quality and temporal limitations. Make a GitHub repository for **code**, and supply its link in the appendix as required by the marking rubric. Keep raw review text and host contact details off public GitHub.

## 8\. Known limitations and risk register

| Priority | Risk / decision | Required action |
| :---- | :---- | :---- |
| **High** | **Brief names Dublin \+ second city; delivery is Austin \+ Barcelona.** | Confirm allowed scope with tutor/coordinator; document any approval or add Dublin. |
| **High** | Review counts are not actual bookings; cumulative counts favour old, long-observed listings. | Avoid causal “booking uplift” claims; consider review-spread and listing-history limitations, distinguish host tenure from listing age. |
| **High** | Model B uses reviews and review scores produced after stays, while excluding zero-review listings. | Treat as explanatory association within a selected sample, not a pre-booking causal model. |
| **High** | Snapshot-time endogeneity / leakage and seasonality. | Present temporal limitations; do not assume current superhost status or current price predates all historical reviews. |
| **Medium** | Many source fields are completely empty (response time, instant booking etc.). | Explicitly note excluded constructs and substitutions, not fabricate missing data. |
| **Medium** | English-only VADER and a small Barcelona translated sample. | State language selection limits. No inference that translated 1,971 comments represent all languages without sampling caveats. |
| **Medium** | Host first-token matching may match brand words or miss name variants. | Keep exploratory `mentions_host`; do not label it service quality or claim perfect accuracy. |
| **Medium** | Description character cap, short-text language misclassification, platform boilerplate. | Report legal/registration cleaning and English-score imputations; retain method notes. |
| **Medium** | Missing prices differ from observed-price listings. | Always keep `price_missing`; consider complete-priced sensitivity analysis. |
| **Medium** | `legal_disclosure` versus `no_description` r=0.9091 in Barcelona; scarce profile-photo/verification zero category. | Keep overlapping indicators out of same main model unless diagnosed; inspect sparse-category coefficient stability despite low VIF. |
| **Medium** | Modelling functions may fail to converge even when VIF is low; earlier Barcelona exploratory NB warned. | Check optimizer status, standard errors and estimates; describe fallbacks transparently. |
| **Low** | Notebook paths, divergent JSON structure, `.gz` MIME labelling, and inconsistent extra columns. | Use verified file IDs, spec-adapter and harmonised predictor sets, not a blind full-table concatenation. |

## 9\. FAQs for the modelling and reporting team

**Q: Which file do I need for Cell 16?**  
A: `Austin_model_data.csv.gz` or `Barcelona_model_data.csv.gz`. Use the city-specific model spec JSON, not the preliminary `features_text` file.

**Q: Must I rerun Cells 1–15?**  
A: No. Saved model-data and scaling/diagnostic files are already delivered. Rerun the notebook only if auditing/revising feature definitions. If `NameError: F13 not defined`, reload the saved file or execute the necessary setup cell; notebook output is not active Python state.

**Q: Is the folder missing the final model results?**  
A: Correct: this delivery covers **preparation through Cell 15**. No formal Cell 16–20 results are among these 20 verified folder items; other team folders may contain work in progress.

**Q: Why are there zeros and NaNs in review-side data?**  
A: Zero reviews is a valid outcome. A missing sentiment/host mention score means there were no *eligible* comments or host-name tokens. Never indiscriminately replace all review-feature NaNs with 0 in Model B.

**Q: Why are Model B samples smaller?**  
A: The common complete-case sample requires reviewed listings with all selected guest-side features: **8,807 Austin** / **10,033 Barcelona**. Use the same mask for Primary vs Alternative AIC/fit comparisons within a city.

**Q: Are VIF checks sufficient to approve the regressions?**  
A: No. VIF screens linear dependence among predictors. It does not show whether a count model has converged, whether effects are robust/significant, or whether post-review features cause bookings.

**Q: What does `review_neg` measure?**  
A: The mean VADER **negative component** of eligible English reviews per listing, **not** the percentage of reviews labelled negative.

**Q: Can we interpret the positive Barcelona `price_vs_area` gap as “raise prices”?**  
A: No. The \+0.848 is an unadjusted tenure-stratified gap, not an intervention effect. Higher price may proxy location, capacity, property quality and selection into listed prices.

**Q: Why does Austin have no `legal_disclosure` effect?**  
A: The identified Austin variable had no variation, so its descriptive gap could not be estimated; the Barcelona dataset did contain legal-only text. This is not evidence of a universal legal-disclosure difference.

**Q: Can we merge the cities by stacking all 149/153 columns?**  
A: Pandas can union columns, but this introduces missing city-only indicators. Harmonise the declared predictors, the target, `host_id`, and `city` deliberately; review city-specific scaling before interpreting pooled effects.

**Q: Why not publish the huge raw datasets and notebooks directly to GitHub?**  
A: The rubric asks for a **GitHub code link**. Keep large or potentially identifying raw review/host text in access-controlled Drive; publish reproducible code, documentation and appropriately de-identified results.

**Q: What is still needed for submission?**  
A: Confirm city scope, finish Cells 16–20 and cross-city tests, validate convergence, prepare literature-linked findings and business recommendations, publish reproducible code on GitHub, and complete the report and AI declaration. The marking rubric specifies a **4,000-word report ±10%** (excluding listed components); if choosing **AI declaration Option B**, its appendix AI-use statement is **300–600 words**.

## 10\. Source ledger and review limitations

- [BU7154 shared project root](https://drive.google.com/drive/folders/1Zqbb_N3AmeUjX6rpX3zatom_KlCOzzOz): contains the guided notebook, report draft(s), team planning, grading rubric, and supporting files.  
- [This completed delivery](https://drive.google.com/drive/folders/1rzzOZScLYM6FEg9jjWq38qvb-WItnOJg): verified two notebooks \+ 18 city outputs on **2026-11-14**.  
- [Upstream Austin](https://drive.google.com/drive/folders/13kDDbXDLuhwHWtMftn16EO4X3r7ihv4a) / [upstream Barcelona](https://drive.google.com/drive/folders/1Bn529DYvWhVVzVaq1QmX1xHZj5lNWdNp): original processing datasets, notebooks and data logs.  
- Lecturer's `Airbnb_Project_Guided.ipynb`, *Airbnb Project Brief*, and `rubric for project report(1) - Tagged.pdf` were reviewed for scope and deliverables. The teammate notebook execution outputs and saved model-spec JSON were inspected. This audit verified **file presence and recorded transformations/outputs**; it **did not rerun every raw computation or independently benchmark the NLP labels**.

**Handover decision:** upstream Cells 1–12 and feature/preparation Cells 13–15 are substantially complete and ready for the modelling lead. Treat the Dublin-versus-two-alternative-cities scope issue and formal model validation as open, high-priority items.