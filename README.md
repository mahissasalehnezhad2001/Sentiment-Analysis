⚡ Real-Time Twitter Sentiment Analysis Dashboard

This project is a real-time data pipeline and dashboard that collects tweets, performs sentiment analysis, stores data, and visualizes insights using an interactive web app.

📌 Overview

The system streams tweets related to energy transition topics, processes sentiment, and displays live analytics.

🔁 Data Pipeline Flow
Twitter API → Kafka → Consumer → MongoDB → Dash Dashboard
🚀 Features
🐦 Real-time Twitter data streaming using Tweepy
⚡ Kafka-based data pipeline for scalable streaming
🧠 Sentiment analysis using TextBlob
🗄️ MongoDB for data storage
📊 Interactive dashboard using Dash & Plotly
🔄 Auto-refreshing visualizations every 5 seconds
📊 Dashboard Visualizations
📋 Recent tweets table
📈 Tweets per day
👤 Most active users
🍩 Sentiment distribution (Donut chart)
🛠️ Tech Stack
Python
Tweepy (Twitter API)
Apache Kafka
PyKafka / Kafka-Python
MongoDB
Pandas
Plotly & Dash
TextBlob (Sentiment Analysis)
⚙️ Installation
1. Clone Repository
git clone https://github.com/your-username/twitter-sentiment-dashboard.git
cd twitter-sentiment-dashboard
2. Install Dependencies
pip install pandas pymongo plotly dash kafka-python pykafka tweepy textblob
3. Start Required Services
Start Zookeeper
Start Kafka Server
Create topic:
kafka-topics.sh --create --topic twitterstream_nl --bootstrap-server localhost:9092
Start MongoDB
mongod
🔑 Twitter API Setup

Add your credentials in the streaming script:

consumer_key = "YOUR_KEY"
consumer_secret = "YOUR_SECRET"
access_token = "YOUR_TOKEN"
access_secret = "YOUR_SECRET"
▶️ Run the Project
Step 1: Start Twitter Stream Producer
python twitter_stream.py
Step 2: Start Kafka Consumer (MongoDB Ingestion)
python kafka_consumer.py
Step 3: Run Dashboard
python dashboard.py
📁 Project Structure
├── kafkatwitterstreaming.py     # Streams tweets and sends to Kafka
├── kafkamongoconsumer.py    # Consumes Kafka data and stores in MongoDB
├── dashboardfinal.py         # Dash app for visualization
├── README.md
💡 How It Works
Tweets are filtered by energy-related keywords
Sentiment is calculated using TextBlob
Data is streamed through Kafka
MongoDB stores structured tweet data
Dash app queries MongoDB and updates visuals live
⚠️ Notes
Ensure Kafka is running before starting producer/consumer
Dashboard auto-refreshes every 5 seconds
Language detection is applied before sentiment analysis
🚀 Future Improvements
Add advanced NLP models (e.g., BERT)
Deploy dashboard to cloud
Add geolocation-based analysis
Improve UI/UX
👤 Author

SeyedehMahissa Salehnezhad
