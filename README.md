# Reading the Fed: FOMC Minutes as Data

## Objective
I used natural language processing to analyze FOMC meeting minutes and examine how the Federal Reserve's language changed in response to economic events.

## Methodology
- Loaded 243 FOMC meeting minutes and cleaned the text by converting it to lowercase, removing non-letter characters and stop words, and reducing words to their dictionary form.
- Built a TF-IDF matrix to identify important and distinctive terms across meeting minutes.
- Calculated net sentiment and uncertainty using word lists based on the Loughran-McDonald approach.
- Plotted sentiment and uncertainty over time to examine changes around major economic events.
- Created a TF-IDF function that calculates a word's score using term frequency and inverse document frequency.
- Compared the distribution of net sentiment before and after March 2020.

## Key Findings
- Recession had the highest TF-IDF score among the tested words in December 2008, coronavirus in March 2020 and tariff in May 2025.
- Coronavirus received a TF-IDF score of 0.01852 in March 2020, while tariff received a score of 0.01205 in May 2025.
- TF-IDF identified emerging economic concerns that fixed sentiment word lists may overlook.
- My TF-IDF function passed all validation checks, including tests on another meeting's minutes and five made-up documents.
- Mean net sentiment decreased from 0.008107 before COVID-19 to 0.003127 afterward, indicating that the Fed's language became less positive.
- Mean uncertainty slightly decreased from 0.021894 to 0.021087, suggesting that the Fed's language did not become more uncertain on average.

Overall, I found that TF-IDF and sentiment analysis measure different aspects of economic communication. TF-IDF identifies distinctive topics, while sentiment analysis measures the tone and uncertainty of the meeting minutes.
