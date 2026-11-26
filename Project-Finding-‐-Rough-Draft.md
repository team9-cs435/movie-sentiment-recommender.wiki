Hey team,

I've completed the initial sentimental anlysis using PySpark and mathplotlib. Here are some findings related to our main research question: **Do movie and television reviews become harsher over time?** 


1. Temporal analysis examines how sentiment data changes over calendar time.

In our project, we look at how customer ratings and the percentage of negative reviews change from 1997 to 2023, regardless of which products are being reviewed.
- **Overall rating trends:** Across 17.3 million reviews, average ratings declined from 4.307 in 2016 to 3.959 in 2021, while negative reviews increased from 10.23% to 22.35%. However, ratings did not decline consistently throughout the entire dataset.

<img width="500" height="300" alt="01_overall_ratings" src="https://github.com/user-attachments/assets/040090e6-7da3-4347-bf7c-a2e1d09fb92c" />

2. Same-product analysis
Same-product analysis examines how ratings for the same individual product (movies or shows) change over time.
- **Same-product analysis:** Among 15,005 products, 53.46% showed improving ratings, 35.07% showed declining ratings, and 11.48% remained relatively stable. we track individual products throughout their reviewing histories.

<img width="500" height="300" alt="02_same_product" src="https://github.com/user-attachments/assets/2a128806-d2aa-4ed3-a3f4-2dd681be3dc2" />



- **Product-age analysis:** Using the first observed review year as a proxy for product age, products aged 11+ years received an average rating of 4.507, compared to 4.161 for products aged 0–2 years.

<img width="500" height="300" alt="03_product_age" src="https://github.com/user-attachments/assets/96b7cff6-5ff5-4c44-972c-df5537f701fa" />


**Declining customer interest:** Review activity decreased by approximately 71% between observed ages 1 and 15, while average ratings increased. This suggests that declining review activity does not necessarily lead to harsher reviews.

<img width="500" height="300" alt="04_review_activity" src="https://github.com/user-attachments/assets/2a223f70-49e5-427d-82d5-38ec4a166b34" />


**Age-matched analysis:** All four product-age groups experienced declining ratings between 2016 and 2021, suggesting that changes in product-age composition alone cannot fully explain the overall decline.These findings help address the professor's concern about separating temporal rating trends from product differences and declining interest.

<img width="500" height="300" alt="05_age_matched" src="https://github.com/user-attachments/assets/e188b8a4-2541-475a-a9c3-38a26781cab2" />

I'm working statistical now to determine whether calendar-year rating declines remain significant after controlling for stable differences between individual products.


