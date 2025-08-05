# News_Headline_Sentiment_Analysis

📘 Project Overview
This project analyzes news headlines to predict their potential impact on the stock market. By leveraging sentiment analysis with a financial domain-specific language model (FinBERT), this system attempts to correlate headline sentiments with market movement.
📊 Dataset
This project uses a combination of datasets that include:
- News headlines from reliable financial news sources.
- Corresponding stock prices for companies mentioned in the news.

You may need to align the headlines with stock price movements on the same or following days.
🛠️ Tools & Technologies
- FinBERT: Pretrained BERT model fine-tuned for financial sentiment classification
- Python
- Transformers (Hugging Face)
- Pandas, NumPy, Matplotlib/Seaborn
- Scikit-learn (optional for additional models/evaluation)
⚙️ Project Workflow
1. Data Collection: Gather historical news headlines and stock prices.
2. Preprocessing: Clean headlines, remove noise, align with stock symbols and time.
3. Sentiment Analysis: Use FinBERT to classify each headline as Positive, Negative, or Neutral.
4. Correlation Analysis: Analyze correlation between sentiment and stock price movement.
5. Visualization: Show distribution of sentiment and stock performance.
📈 Expected Outcomes
- Identify sentiment trends across headlines.
- Measure how often sentiments correlate with stock price changes.
- Evaluate potential use cases for trading signals or alerts.
🔮 Future Improvements
- Incorporate more complex models for time-series forecasting using sentiment data.

Average Sentiment Scores by Stock Market Movement (Label):
<img width="846" height="547" alt="Average Sentiment Scores by Stock Market Movement (Label)" src="https://github.com/user-attachments/assets/e7a55649-8283-486c-b596-a3f875ae86cc" />

Sentiment by Label:
<img width="1189" height="574" alt="Sentiment by Label" src="https://github.com/user-attachments/assets/133821aa-114f-4241-86c1-41bbe8a1000b" />


- Extend analysis to include social media or Reddit financial forums.
- Fine-tune FinBERT on specific sectors or regional news data.
