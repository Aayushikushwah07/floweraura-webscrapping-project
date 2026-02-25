# floweraura-webscrapping-project
🌸 FlowerAura Review Sentiment Analysis

📌 Project Overview This project performs web scraping and sentiment analysis on customer reviews of a FlowerAura product. The goal is to analyze customer feedback, identify sentiment trends, and generate actionable business insights using Python and NLP techniques.

🎯 Objectives:

Scrape 400+ customer reviews from FlowerAura.
Clean and preprocess review text using NLP techniques.
Perform sentiment analysis using TextBlob.
Analyze rating vs sentiment correlation.
Generate visual insights using data visualization.
🛠️ Tools & Technologies Used: Python Libraries like-

BeautifulSoup – Web scraping
Requests – Fetching webpage content
Pandas – Data cleaning & analysis
NLTK – Text preprocessing
TextBlob – Sentiment analysis
Matplotlib & Seaborn – Visualization
WordCloud – Word frequency analysis
📊 Dataset Description: The dataset contains-

Reviewer Name
City
Occasion (if available)
Posted Date
Rating (1–5 stars)
Review Text
Total Reviews Collected: 490+
🧹 Data Cleaning & Preprocessing:

Removed duplicate reviews
Handled missing values
Converted ratings to numeric format
Converted text to lowercase
Removed special characters and punctuation
Removed stopwords
Applied lemmatization
💬 Sentiment Analysis:

Calculated polarity score using TextBlob
Classified reviews as:
Positive (Polarity ≥ 0.1)
Negative (Polarity < 0.1)
Analyzed sentiment distribution
Compared average rating vs sentiment
📈 Key Insights:

Majority of reviews are positive.
Higher ratings strongly correlate with positive sentiment.
Positive reviews frequently mention words like “fresh”, “delivery”, and “quality”.
Negative reviews highlight delivery delays or packaging issues.
📌 Business Recommendations:

Focus marketing on product freshness and quality.
Improve logistics efficiency to reduce delivery complaints.
Highlight positive customer experiences in promotions.
