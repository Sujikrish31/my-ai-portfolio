AI Coding – E-Commerce Restricted Chatbot
Project: E-Commerce Restricted Chatbot
Technology: Python, Streamlit, Groq API, LLM

1. Code written by AI
AI helped generate the Python code for an e-commerce chatbot with the following features:

Streamlit-based chatbot interface.

Groq API integration for AI-generated responses.

System prompt to restrict answers to e-commerce-related questions.

Chat history using st.session_state.

API key input through the sidebar.

Clear Chat functionality.

Error handling for API failures.

2. One bug found
Bug: Incorrect or unavailable Groq model name.

The application generated an API error when calling the Groq model. The chatbot could not generate responses.

3. Fix applied
I checked the model name in the API request and replaced it with a model identifier available to my Groq account.

Example:

response = client.chat.completions.create(    model="available-model-name",    messages=messages,    temperature=0.2,    max_completion_tokens=500)
Note: The exact replacement model name is not confirmed in the uploaded code.

4. How I found the bug
I ran the application using Streamlit.

I entered my Groq API key.

I submitted an e-commerce-related question.

I observed the API error in the application.

I checked the Groq API call and identified the model configuration as the issue.

I corrected the model name and tested the chatbot again.

5. Learning outcome
I learned that AI-generated code may contain incorrect API configurations. I also learned how to read error messages, debug API integration issues, update model configurations, and test the application after fixing bugs.

Key takeaway: AI can speed up coding, but understanding, debugging, and validating the generated code are essential for building a working application.
