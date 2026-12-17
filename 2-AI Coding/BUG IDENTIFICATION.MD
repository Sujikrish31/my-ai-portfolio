AI Coding – Bug Identification and Fixing

## Project Name: Course Feedback Summarizer

### 1. Problem Identified

While testing my Course Feedback Summarizer application, I found that the application opened successfully, but the AI analysis step failed.

The error message indicated that the Groq API key was not found. The application could not connect to the Groq API because the API key was not configured in the deployed Streamlit application.

### 2. Code Used

**Python code to retrieve the API key:**

```python
import streamlit as st
import os

GROQ_API_KEY = st.secrets.get(
    "GROQ_API_KEY",
    os.getenv("GROQ_API_KEY", "")
)

if not GROQ_API_KEY:
    st.error("Groq API key not found. Please configure it.")
    st.stop()
```

### 3. Bug / Issue Found

- The deployed application did not have the required Groq API key.
- The application could not authenticate with the Groq API.
- As a result, the AI-powered feedback analysis could not run.

### 4. How I Fixed It

1. Opened the Streamlit Cloud dashboard.
2. Selected my deployed application.
3. Opened Manage App and Settings.
4. Went to the Secrets section.
5. Added the Groq API key using the following format:

```toml
GROQ_API_KEY = "your_new_groq_api_key"
```

6. Saved the settings and restarted the application.
7. Tested the application again to check whether the AI analysis could access the API key.

### 5. Result

The issue was identified as a missing deployment configuration. Adding the API key to Streamlit Secrets provides the application with the required credentials to access the Groq API.

### 6. What I Learned

- How to identify and troubleshoot API configuration issues.
- How to use environment variables and Streamlit Secrets.
- How to connect Python applications with external AI APIs.
- Why API keys must be stored securely and never uploaded to GitHub.
- How to test and debug an AI-powered application.
