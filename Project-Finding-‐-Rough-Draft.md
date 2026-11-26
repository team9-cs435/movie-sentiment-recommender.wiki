Hey team,

I've completed the initial sentimental anlysis using PySpark and mathplotlib. Here are some interesting findings related to our main research question: **Do movie and television reviews become harsher over time?** 

** Temporal analysis examines overall customer rating trends across calendar years to identify periods when ratings improve or decline.

Same-product analysis tracks ratings for individual products throughout their reviewing histories to reduce the influence of stable differences in product quality.

Product-age analysis examines how ratings and review activity change as products age. We also compare similarly aged products across different calendar years to investigate whether product aging explains declining ratings. **

1. Temporal analysis
Temporal analysis examines how data changes over calendar time.

In our project, we examine how customer ratings and the percentage of negative reviews change from 1997 to 2023, regardless of which products are being reviewed.
- **Overall rating trends:** Across 17.3 million reviews, average ratings declined from 4.307 in 2016 to 3.959 in 2021, while negative reviews increased from 10.23% to 22.35%. However, ratings did not decline consistently throughout the entire dataset.
- **Same-product analysis:** Among 15,005 qualifying products, 53.46% showed improving ratings, 35.07% showed declining ratings, and 11.48% remained relatively stable.

2. Same-product analysis
Same-product analysis examines how ratings for the same individual product change over time.

Instead of comparing all movies in 2016 against all movies in 2021, we track individual products throughout their reviewing histories.
- **Product-age analysis:** Using the first observed review year as a proxy for product age, products aged 11+ years received an average rating of 4.507, compared to 4.161 for products aged 0–2 years.


- **Declining customer interest:** Review activity decreased by approximately 71% between observed ages 1 and 15, while average ratings increased. This suggests that declining review activity does not necessarily lead to harsher reviews.
- **Age-matched analysis:** All four product-age groups experienced declining ratings between 2016 and 2021, suggesting that changes in product-age composition alone cannot fully explain the overall decline.

These findings help address the professor's concern about separating temporal rating trends from product differences and declining interest.

I'm now moving on to statistical testing using product fixed-effects regression to determine whether calendar-year rating declines remain significant after controlling for stable differences between individual products.

I've attached charts illustrating the main findings. At this stage, the results show descriptive relationships rather than proof that customers themselves are becoming more critical.