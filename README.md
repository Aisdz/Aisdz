
<h1 align="center">Aisultan Zhakupbayev</h1>

<p align="center">
  <strong>Data Science &amp; Machine Learning</strong> &nbsp;·&nbsp; Almaty, Kazakhstan
</p>

<p align="center">
  <a href="https://github.com/Aisdz/Aisdz/blob/main/cv_aisultan.pdf?raw=1"><img src="https://img.shields.io/badge/Download_CV-800020?style=for-the-badge&amp;logo=files&amp;logoColor=white" alt="Download my CV (PDF)"></a>&nbsp;
  <a href="mailto:aisultanzhakupbaev@gmail.com"><img src="https://img.shields.io/badge/Email-30363D?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email Aisultan"></a>&nbsp;
  <a href="https://t.me/aisdz"><img src="https://img.shields.io/badge/Telegram-30363D?style=for-the-badge&amp;logo=telegram&amp;logoColor=white" alt="Telegram @aisdz"></a>
</p>

I study Statistics and Data Science at SDU University and expect to graduate in May 2027. I’m looking for a **data science or machine learning internship**.

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### TrashScan

**Where can I recycle this in Almaty?**

Take a photo of a household item. TrashScan identifies the material, explains how to prepare it and filters **246 drop-off points** by what they accept.

<a href="https://yokosowatashino-trashscan.hf.space/"><img src="https://img.shields.io/badge/TrashScan-Live_demo-800020?style=for-the-badge&amp;labelColor=30363D" alt="Open the TrashScan demo"></a>

[Website code](https://github.com/Aisdz/trashscan-web) · Flask · Supabase

</td>
<td width="50%" valign="top">

### DocLens

**Which page answers my question?**

Search **16,621 passages** across three textbooks. Try “Python tuples” to see the top three matches with book titles and PDF page numbers.

<a href="https://aisdz.github.io/DocLens/"><img src="https://img.shields.io/badge/DocLens-Live_demo-800020?style=for-the-badge&amp;labelColor=30363D" alt="Open the DocLens demo"></a>

[Source code](https://github.com/Aisdz/DocLens) · PyTorch · MiniLM

</td>
</tr>
</table>

<details>
<summary><strong>How I built and evaluated both projects</strong></summary>

### TrashScan

On a team of three, I trained the classifier, built and tested the Flask app and Telegram bot, and deployed the site on Hugging Face Spaces. Users can switch between English and Russian. Both interfaces save user feedback in Supabase.

I fine-tuned ConvNeXt-Tiny for seven waste categories. It classified **41 of 50 independent test photos** correctly. When the two leading scores are close, the app asks the user to check the result.

### DocLens

I indexed 4,281 PDF pages, trained two neural rerankers on SQuAD and evaluated six retrieval methods on 126 textbook questions. Hybrid search put the reference page first most often. A neural reranker found it more often when readers could check three results.

| Reference page rank | Best method | Hits | BM25 |
| --- | --- | ---: | ---: |
| First | Hybrid search | **54/126** | 47/126 |
| Top three | Neural reranker trained with random negatives | **80/126** | 72/126 |

BM25 and TF-IDF run live in the browser. **Compare models** shows the saved results for all six methods.

[Research notebook](https://github.com/Aisdz/DocLens/blob/main/DocLens.ipynb) · [All 756 rankings](https://github.com/Aisdz/DocLens/blob/main/results/rankings.csv)

</details>

## More projects

| Project | What I built or measured |
| --- | --- |
| [Krisha.kz](https://github.com/Aisdz/krisha-kz-project) | Built a Telegram bot to compare apartment asking prices with estimates. On 1,400 held-out listings, XGBoost cut mean absolute error by **20.2%** versus a random forest, from KZT 8.66M to KZT 6.91M. |
| [Kolesa.kz](https://github.com/Aisdz/kolesa-toyota-price-prediction) | Compared three models on 13,292 Toyota listings and built a Streamlit app. XGBoost reached **R² = 0.950** with a mean absolute error of KZT 1.34M on the 20% validation split. |
| [Coffee sales](https://github.com/Aisdz/coffee-dashboard) | Analyzed **3,636 purchases** across eight drinks. Sales peaked between 10 and 11 a.m. I compared 30-day revenue forecasts from SARIMA and Prophet. |
| [Movie recommender](https://github.com/Aisdz/Movie-Recommender) | Used TF-IDF and cosine similarity to recommend ten films based on plot, cast, director and genre. |
| [Waste classification](https://github.com/Aisdz/garbage-classifier-2) | Compared [a custom CNN](https://github.com/Aisdz/garbage-classifier-1) and EfficientNetB0 on a ten-class image dataset before building TrashScan. |

## Tools I use

- **Data and statistics** · Python, SQL, R, pandas, NumPy, Matplotlib, Seaborn
- **Machine learning** · PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, Sentence Transformers
- **Applications and databases** · Flask, Streamlit, PostgreSQL, Supabase, Oracle APEX, PL/SQL, Git

I speak Kazakh, Russian and English. You can reach me at [aisultanzhakupbaev@gmail.com](mailto:aisultanzhakupbaev@gmail.com).
