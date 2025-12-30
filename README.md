# Amazon Sales Analysis

An exploratory notebook that cleans Amazon product review data, visualizes sales patterns, and uses the OpenAI API to detect the emotional tone of customer feedback.

## Project Goals
- Identify common complaints and sentiment signals within product categories.
- Explore pricing and discount patterns across Amazon listings.
- Experiment with LLM-powered emotion detection for review text.

## Repository Layout
- `LLMs.ipynb` — main notebook covering data understanding, cleaning, visualization, and LLM-based emotion analysis.
- `data/amazon.csv` — Kaggle-sourced dataset of product details and reviews (1,465 rows, 16 columns).
- `requirements.txt` — minimal Python dependencies for the notebook.

## Dataset Snapshot
- Key columns: `product_name`, `category`, `discounted_price`, `actual_price`, `discount_percentage`, `rating`, `rating_count`, `review_title`, `review_content`.
- Average discount: ~47.7% across listings; average rating: ~4.10 stars after parsing text values.
- Largest categories by count include USB cables (233 rows), smart watches (76), smartphones (68), smart TVs (63), and in-ear headphones (52).
- Some `rating_count` entries are missing and are filled with `0` during cleaning.

## Environment Setup
1. **Python**: Use Python 3.10+.
2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
   ```
3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
4. **NLTK resources**: If you hit tokenizer/lemmatizer errors, download the data once in Python:
   ```python
   import nltk
   nltk.download("punkt"); nltk.download("stopwords"); nltk.download("wordnet")
   ```
5. **OpenAI API key** (for emotion tagging): set `OPEN_API_KEY` in your environment or `.env` file before running the LLM cells.

## Running the Notebook
1. Launch Jupyter (e.g., `jupyter notebook LLMs.ipynb`) or open the notebook in VS Code.
2. Run cells sequentially:
   - **Data understanding & cleaning**: type fixes, missing-value handling for `rating_count`, and removal of redundant ID/link fields.
   - **EDA**: distribution plots for numeric fields and category-level counts.
   - **Text preprocessing**: regex cleanup, stopword removal, lemmatization, and word cloud generation for review content.
   - **LLM emotion detection**: sends cleaned review text to the OpenAI API to label emotions and aggregates frustration-heavy products and categories.
3. If you prefer to avoid API calls/costs, skip or comment out the LLM cells; earlier steps run offline.

## Notable Findings
- High discounts are common (median near 50%), suggesting aggressive promotional pricing in the sample.
- Reviews cluster around 4-star ratings, with a long tail of heavily reviewed HDMI cables and audio accessories.
- Frustration-heavy products highlighted in the notebook include several portable blenders, a fitness watch, heaters, and small appliance accessories — useful flags for quality checks.
