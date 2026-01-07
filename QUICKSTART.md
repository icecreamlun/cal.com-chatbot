# 🚀 Cal.com Chatbot Quick Start

This guide provides a concise set of instructions to get the Cal.com Chatbot running locally.

## Prerequisites

- Python 3.8+
- An [OpenAI API Key](https://platform.openai.com/account/api-keys)
- A [Cal.com](https://cal.com) account

## Step 1: Configure Environment

1.  **Copy the environment template:**

    ```bash
    cp env.example .env
    ```

2.  **Edit the `.env` file and add your credentials:**

    ```ini
    # OpenAI
    OPENAI_API_KEY=your_openai_api_key

    # Cal.com
    CALCOM_API_KEY=your_cal.com_api_key
    CALCOM_USER_EMAIL=your_cal.com_email
    CALCOM_EVENT_TYPE_ID=your_cal.com_event_type_id
    ```

    - You can find your `CALCOM_API_KEY` in your Cal.com **Settings > Developer > API Keys**.
    - The `CALCOM_EVENT_TYPE_ID` is in the URL of any event type you have created (e.g., `/event-types/{EVENT_TYPE_ID}`).

## Step 2: Install Dependencies

1.  **Install backend dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

2.  **Install frontend dependencies:**

    ```bash
    pip install -r frontend/requirements.txt
    ```

## Step 3: Run the Application

1.  **Start the backend server:**

    Open a terminal and run:

    ```bash
    python -m calcom_chatbot.main
    ```

    The backend will be running at `http://localhost:8001`.

2.  **Start the frontend UI:**

    Open a **new terminal** and run:

    ```bash
    streamlit run frontend/streamlit_app.py
    ```

    The frontend will be available at `http://localhost:8501`.

## Step 4: Open in Browser

Open your web browser and navigate to `http://localhost:8501` to start chatting with the bot.
