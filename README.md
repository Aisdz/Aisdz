# Aisultan Zhakupbayev

**Data Science & Machine Learning** · Almaty, Kazakhstan

I study Statistics and Data Science at SDU University and expect to graduate in May 2027. I’m looking for a **data science or machine learning internship**. My latest projects help people find recycling points in Almaty and search textbooks by question.

[**Download my CV**](https://github.com/Aisdz/Aisdz/blob/main/cv_aisultan.pdf?raw=1) · [Email](mailto:aisultanzhakupbaev@gmail.com) · [Telegram](https://t.me/aisdz)

## Try my projects

### [TrashScan](https://yokosowatashino-trashscan.hf.space/) · Where can I recycle this in Almaty?

Upload a photo of a household item or use the camera. TrashScan identifies the material, explains how to prepare it and lets you filter **246 drop-off points** by what they accept. The interface works in English and Russian.

I worked on a team of three. I trained the classifier, built and tested the Flask app and Telegram bot, and deployed the site on Hugging Face Spaces. Both interfaces save user feedback in Supabase.

I fine-tuned ConvNeXt-Tiny for seven categories. It classified **41 of 50 independent test photos** correctly. When the two leading scores are close, the app asks the user to check the result.

[Open TrashScan](https://yokosowatashino-trashscan.hf.space/) · [Website code](https://github.com/Aisdz/trashscan-web)

### [DocLens](https://aisdz.github.io/DocLens/) · Which page answers my question?

Try **Python tuples** in the search demo. It returns three passages with their book titles and PDF page numbers. I indexed **16,621 passages** across 4,281 pages from three textbooks.

I trained two neural rerankers on SQuAD and evaluated six retrieval methods on 126 textbook questions. Hybrid search put the reference page first most often. A neural reranker did better when readers could check three results.

| What matters to the reader? | Best result on this benchmark | BM25 |
| --- | --- | --- |
| The reference page appears first | Hybrid search · **54/126** | 47/126 |
| The reference page appears in the top three | Neural reranker trained with random negatives · **80/126** | 72/126 |

BM25 and TF-IDF run live in the browser. **Compare models** lets you explore the saved results for all six methods.

[Search the books](https://aisdz.github.io/DocLens/) · [Code](https://github.com/Aisdz/DocLens) · [Research notebook](https://github.com/Aisdz/DocLens/blob/main/DocLens.ipynb) · [All 756 rankings](https://github.com/Aisdz/DocLens/blob/main/results/rankings.csv)

## More projects

| Project | What I built or measured |
| --- | --- |
| [Krisha.kz apartment prices](https://github.com/Aisdz/krisha-kz-project) | Built a Telegram bot to compare asking prices with estimates. On 1,400 held-out listings, XGBoost reduced mean absolute error by **20.2%** versus a random forest, from KZT 8.66M to KZT 6.91M. |
| [Kolesa.kz Toyota prices](https://github.com/Aisdz/kolesa-toyota-price-prediction) | Compared three models on 13,292 cleaned listings and built a Streamlit app. XGBoost reached **R² = 0.950** and a mean absolute error of KZT 1.34M on the 20% validation split. |
| [Coffee sales and forecasting](https://github.com/Aisdz/coffee-dashboard) | Analyzed 3,636 purchases across eight drinks. Sales peaked between **10 and 11 a.m.** I compared 30-day revenue forecasts from SARIMA and Prophet. |
| [Movie recommender](https://github.com/Aisdz/Movie-Recommender) | Combined plots, cast, directors and genres with TF-IDF and cosine similarity to suggest ten related films in Streamlit. |
| [Earlier waste classifier](https://github.com/Aisdz/garbage-classifier-2) | Compared [a custom CNN](https://github.com/Aisdz/garbage-classifier-1) and EfficientNetB0 on a separate ten-class image dataset. This experiment preceded TrashScan. |

## Tools I use

- **Data and statistics** · Python, SQL, R, pandas, NumPy, Matplotlib, Seaborn
- **Machine learning** · PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, Sentence Transformers
- **Applications and databases** · Flask, Streamlit, PostgreSQL, Supabase, Oracle APEX, PL/SQL, Git

I speak Kazakh, Russian and English. Feel free to reach out at [aisultanzhakupbaev@gmail.com](mailto:aisultanzhakupbaev@gmail.com).
