# 🏥 Hospital Bed Management with Apache Spark & Kafka

This project analyzes hospital patient data using both **batch processing** and **real-time streaming**.

## ⚙️ Technologies
- Apache Spark 3.5.3
- Apache Kafka 3.6
- Python 3
- PySpark
- Kafka-Python

## 🧠 Features
- Batch analysis: averages, satisfaction, hospital stay duration
- Real-time analysis: live stream of patient data via Kafka
- Streaming analytics in Spark with live dashboards

## 🚀 Run
1. Start Zookeeper and Kafka
2. Create topic:
   ```bash
   kafka-topics.sh --create --bootstrap-server localhost:9092 --topic patients_stream --partitions 1 --replication-factor 1
