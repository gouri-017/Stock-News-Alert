# Stock News Alert

A Python-based project that monitors daily stock price movements and retrieves related financial news using external APIs. It compares closing prices across consecutive trading days and fetches relevant news articles when the percentage change crosses a predefined threshold.

## Features

- Fetches daily stock market data using the Alpha Vantage API.
- Compares closing prices across consecutive trading days.
- Calculates percentage changes in stock prices.
- Checks whether price movements exceed a predefined threshold.
- Retrieves related financial news articles using the Marketaux API.
- Includes an email notification function using Python's `smtplib` (currently disabled by default).
- Uses environment variables to manage API keys and email credentials.

## How It Works

1. The company and its corresponding stock and news symbols are configured in the script.
2. The application fetches daily stock price data from Alpha Vantage.
3. It compares the latest available closing price with the previous trading day's closing price.
4. It calculates the percentage change in stock prices.
5. If the change meets or exceeds the configured threshold, it fetches related news articles from Marketaux.
6. Retrieved articles are displayed, with an email notification function available for sending alerts.

## Technologies Used

- Python
- Requests
- Alpha Vantage API
- Marketaux API
- smtplib
- python-dotenv

## Project Structure

```text
Stock-News-Alert/
├── main.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Stock-News-Alert.git
cd Stock-News-Alert
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project directory and add the required credentials:

```env
Stock_api=your_alpha_vantage_api_key
News_api=your_marketaux_api_key
mail1=your_sender_email
mail2=your_receiver_email
new_gmail_pass=your_email_app_password
```

Never upload your `.env` file or expose your API keys and email credentials publicly.

### 4. Run the application

```bash
python main.py
```

## Current Limitations

- Stock and company symbols are hardcoded.
- The percentage-change threshold is configured in the source code.
- Email notifications are implemented but disabled by default.
- API error handling can be improved.

## Future Improvements

- Allow users to select companies dynamically.
- Make the percentage-change threshold configurable.
- Improve API error handling and validation.
- Enable email notifications.
- Support monitoring multiple stocks.

## Disclaimer

This project was developed for educational purposes to practice Python programming, API integration, data processing, and email automation. It does not execute trades or provide investment recommendations.