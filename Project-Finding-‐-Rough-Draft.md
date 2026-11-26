Hey team,

I've completed the initial sentimental anlysis using PySpark and mathplotlib. Here are some findings related to our main research question: **Do movie and television reviews become harsher over time?** 


1. Temporal analysis
Temporal analysis examines how data changes over calendar time.

In our project, we examine how customer ratings and the percentage of negative reviews change from 1997 to 2023, regardless of which products are being reviewed.
- **Overall rating trends:** Across 17.3 million reviews, average ratings declined from 4.307 in 2016 to 3.959 in 2021, while negative reviews increased from 10.23% to 22.35%. However, ratings did not decline consistently throughout the entire dataset.
- **Same-product analysis:** Among 15,005 products, 53.46% showed improving ratings, 35.07% showed declining ratings, and 11.48% remained relatively stable.

2. Same-product analysis
Same-product analysis examines how ratings for the same individual product change over time.

we track individual products throughout their reviewing histories.
- **Product-age analysis:** Using the first observed review year as a proxy for product age, products aged 11+ years received an average rating of 4.507, compared to 4.161 for products aged 0–2 years.


- **Declining customer interest:** Review activity decreased by approximately 71% between observed ages 1 and 15, while average ratings increased. This suggests that declining review activity does not necessarily lead to harsher reviews.


These findings help address the professor's concern about separating temporal rating trends from product differences and declining interest.

I'm doing statistical now to determine whether calendar-year rating declines remain significant after controlling for stable differences between individual products.

I've attached charts for the findings above.
<img width="1417" height="789" alt="03_product_age" src="https://github.com/user-attachments/assets/91440da6-e267-41ad-8e22-1f3f905052d2" />
<img width="1777" height="789" alt="04_review_activity" src="https://github.com/user-attachments/assets/030b5f5c-6a1b-4869-8de8-5d8b0feec979" />
<img width="1777" height="879" alt="05_age_matched" src="https://github.com/user-attachments/assets/eadc8571-9cd2-453f-b466-df6bc8ab36d3" />
<img width="1777" height="843" alt="01_overall_ratings" src="https://github.com/user-attachments/assets/394a5f49-5068-4807-9cd3-444391c0d1d1" />
<img width="1417" height="788" alt="02_same_product" src="https://github.com/user-attachments/assets/31fe44e0-8bcf-40e3-9ecd-d3facafe24ef" />
