# Stocker

A Flask-based stock trading web app with AWS DynamoDB for data storage and AWS SNS for notifications.

## Features
- User signup/login with trader and admin roles
- Buy and sell stocks
- Portfolio tracking
- Admin dashboard for managing users and stock listings
- Email notifications on account and transaction events via SNS

## Setup

### 1. Install dependencies
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure AWS credentials
Copy `.env.example` to `.env` and fill in your AWS access key, secret key, and region.
```bash
cp .env.example .env
```

### 3. Create the DynamoDB tables
```bash
python3 setup_dynamodb.py
```

### 4. Set up SNS notifications
Create two SNS topics in your AWS account and set `USER_ACCOUNT_TOPIC_ARN` and `TRANSACTION_TOPIC_ARN` in `.env`.

### 5. Run the app
```bash
python3 app.py
```
Visit `http://localhost:5000`.
