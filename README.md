# SemProject_MLEngine

ML engine for **Makao** — an on-demand mobile marketplace for discovering houses, hotels and motels to rent or buy in Kenya.

**ICS 3202: Artificial Intelligence** · Bachelor of Science in Informatics & Computer Science · Strathmore University, School of Computing and Engineering Sciences

### Members

| Admission no. | Name |
|---|---|
| 189736 | Brian Mathara |
| 192083 | Gabriel Osugo |
| 191600 | Shone Kahuria |

---

## Deliverable 1 — Dataset Identification & Exploration

[`Nairobi_Airbnb_Listings_Exploration.ipynb`](Nairobi_Airbnb_Listings_Exploration.ipynb)

The notebook covers the three instructions for this deliverable:

1. **Dataset discovery** — nine open-source datasets relevant to the research area, split into Kenyan accommodation/property listings and accommodation search-interaction logs.
2. **Expected output variable** — the target variable the final application would predict, identified for every dataset found.
3. **Data exploration** of the selected dataset, answering questions (a) to (d).

### Selected dataset

**Inside Airbnb — Nairobi, Kenya**, detailed listings, scrape of **15 June 2026**.

* Source: <https://insideairbnb.com/get-the-data/>
* Direct URL used by the notebook (date-pinned, so results reproduce exactly):
  `https://data.insideairbnb.com/kenya/nairobi/nairobi/2026-06-15/data/listings.csv.gz`
* **22,008 rows × 90 columns**
* Expected output variable: **`review_scores_rating`** — the predicted guest-satisfaction score, used as the ranking score that orders search results in the app.

It was selected over five other Kenyan datasets because it is the only one that is both large enough to train and validate a model and carries an outcome variable describing *how a listing performed*, rather than price alone.

### Key findings

| | |
|---|---|
| Rows × columns | 22,008 × 90 (1,980,720 data items) |
| Datatypes | `float64` (32 columns), `int64` (30), `object`/`str` (28) |
| Complete? | **No** — 469,354 missing items (23.70%); 40 of 90 columns affected; 14 columns entirely empty; **0 rows** are complete |
| Headline result | **59.42% of listings (13,078) carry no review score at all**, and every one of them has `number_of_reviews == 0` — missing not at random, concentrated in the newest listings |

That last figure is the finding that matters for the project. The literature reviewed for Makao showed that deployed accommodation-ranking systems assume an interaction density this market does not have. This exploration measures that scarcity on Kenyan data directly: cold-start is not an edge case for the engine to handle later, it is the majority case.

## Running the notebook

Open it in Google Colab and run all cells. The dataset is read straight from the date-pinned Inside Airbnb URL, so no upload or Kaggle account is needed. The only dependencies are `numpy` and `pandas`, both pre-installed in Colab.

## Deliverable 3 — Model Implementation & Validation

[`Multinomial_Naive_Bayes_Final.ipynb`](Multinomial_Naive_Bayes_Final.ipynb)

This deliverable implements and validates the Makao chatbot's Multinomial Naive
Bayes intent classifier, BM25 article retriever, and tone-rule smoke test. It also
contains the EDA and data-quality checks used to support the implementation.

### Deliverable separation

- **Deliverable 1:** [`Nairobi_Airbnb_Listings_Exploration.ipynb`](Nairobi_Airbnb_Listings_Exploration.ipynb)
  contains dataset identification and exploration.
- **Deliverable 3:** [`Multinomial_Naive_Bayes_Final.ipynb`](Multinomial_Naive_Bayes_Final.ipynb)
  contains model training, evaluation, retrieval, and validation.

The Android chatbot fixtures used by the Deliverable 3 notebook are in
[`android/app/src/main/assets/chatbot/`](android/app/src/main/assets/chatbot/).
The compressed Deliverable 3 demonstration recording is
[`Screen Recording 2026-11-26 200414.zip`](Screen%20Recording%202026-11-26%20200414.zip).

## Data source and licence

Data from [Inside Airbnb](http://insideairbnb.com/), used under its public non-commercial data terms, for academic coursework.

> Inside Airbnb. (2026). *Nairobi, Kenya — detailed listings data* [Data set], scrape of 15 June 2026. http://insideairbnb.com/get-the-data/
