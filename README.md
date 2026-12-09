# ecb-climate-speeches-nlp
NLP analysis of ECB speeches on climate change, 1997–2026
# The Rise and Fall of Climate in ECB Communication

**How has the European Central Bank's attention to climate change changed over time, who drives it, and was it crowded out when inflation returned in 2022?**

An NLP analysis of ~2,700 English speeches by ECB Executive Board members (1997–2026).
Group project for *QMSSGR5067: Natural Language Processing for the Social Sciences*, Columbia University (Fall 2026).

---

## 📌 Key findings

- **Climate talk is recent and concentrated in time.** It was nearly absent for 20 years, started rising in 2018, peaked in 2021, and then faded. **94%** of all climate terms in 30 years appear under President Lagarde, whose term accounts for only **22%** of speeches.
- **A few speakers drive it.** Frank Elderson gave **10%** of Lagarde-era speeches but **38%** of all climate talk.
- **Climate faded on its own, not because of inflation.** Topic modeling shows climate attention declined after 2021, but inflation talk explains only about **3%** of that decline.
- **Tone did not change.** Sentiment in climate- and inflation-related sentences showed no significant shift after 2022.
- **Each era has its own vocabulary.** Speeches cluster by era, and the breaks fall at crises (1999 euro launch, 2009 financial crisis, 2020 pandemic), not at changes of president.

## 🗂️ Data

- Source: ECB public speeches archive
- Cleaning: 3,086 raw speeches → removed empty/very short texts and non-English speeches → **2,696 English speeches (1997–2026)**
- The raw data is not redistributed in this repository; see the source link above.

## 🛠️ Methods

| Question | Method |
|---|---|
| When did climate talk rise, and who drives it? | Dictionary-based term counts, normalized per 1,000 words |
| Was climate crowded out by inflation? | LDA topic modeling on 13,105 paragraphs |
| Did tone change after 2022? | VADER sentiment analysis with Welch's t-tests |
| Do speeches cluster by era or topic? | TF-IDF, cosine similarity, k-means and hierarchical clustering |
| Can text predict the presidency? | Supervised text classification *(in progress)* |

**Tools:** Python · pandas · scikit-learn · gensim · NLTK / spaCy · matplotlib

## 👥 Team
 Delgado ·  Zheng · Wang ·  Azra · **Siyuqi He**

My role: data collection, cleaning and shared preprocessing; trend and speaker-level analysis of climate attention (H1).

## 🚧 Status

Code and notebooks will be added after the course ends (December 2026).
