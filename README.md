# Generative AI Module

**STUDENT NAME:** SUJITHA K

**COURSE:** GENERATIVE AI MODULE

## 1. Overall Learning Outcomes

Through the Generative AI module, I gained practical knowledge of Python programming, Generative AI, prompt engineering, API integration, chatbot development, and Streamlit application development. I learned how to build AI-powered applications that solve real-world problems by combining traditional programming with Generative AI.

## 2. Projects Completed and Skills Learned

| Project | Key Skills Learned |
|---|---|
| **Customer Feedback Summary** | Python, Pandas, Groq API integration, prompt engineering, feedback analysis, AI summarization, data validation and Markdown report generation. |
| **Bank Support Bot** | Conversational AI, chatbot development, prompt engineering, customer query handling and automated responses. |
| **Image Classifier** | Image uploading, image recognition, image understanding, vision AI integration and image classification concepts. |
| **E-Commerce Bot** | AI chatbot development, system prompts, shopping-related query handling, product information and customer support. |
| **AI Scratch** | Machine learning fundamentals, handwritten digit recognition, model training, prediction and accuracy evaluation. |

## 3. Technical Skills Acquired

- **Python Programming:** Writing functions, handling data, using conditions, loops and developing applications.
- **Generative AI:** Understanding Large Language Models (LLMs) and developing AI-powered applications.
- **Prompt Engineering:** Creating effective prompts and system instructions to generate relevant responses.
- **API Integration:** Connecting applications with AI services and handling API responses.
- **Streamlit:** Developing interactive and user-friendly web applications.
- **Pandas:** Data processing, calculations, dataset handling and CSV operations.
- **Chatbot Development:** Building conversational applications for banking and e-commerce customer support.
- **Image Recognition:** Understanding image-based AI applications and classification techniques.
- **Machine Learning:** Understanding model training, predictions and performance evaluation.
- **Error Handling:** Identifying and resolving API, programming and application errors.
- **GitHub:** Uploading, organizing and managing project source code.

## 4. Challenges and Learning

During these projects, I faced challenges such as API errors, unavailable AI models, package installation issues, incorrect API request formats and difficulties in generating accurate AI responses.

I learned to debug errors, select suitable AI models, improve prompts, validate AI-generated outputs, manage API keys securely and test applications before submission.

One important lesson was that AI should not be used for every task. For example, Python and Pandas can perform accurate data calculations in the Customer Feedback Summary project, while Generative AI helps identify feedback themes and generate meaningful summaries.

## 5. Overall Reflection

The Generative AI module helped me move from understanding AI concepts to developing practical AI-powered applications. Through these projects, I gained experience in building chatbots, working with image-based AI, integrating APIs, processing datasets and exploring machine learning concepts.

I also learned that successful AI application development requires a combination of programming knowledge, problem-solving skills, prompt engineering, testing and responsible AI usage.

**My biggest takeaway:** I learned how to combine traditional programming with Generative AI to develop useful, interactive and real-world applications. Going forward, I aim to improve my knowledge of advanced AI models, Retrieval-Augmented Generation (RAG), Agentic AI and AI application deployment.
1. Project goal
   
The Course Feedback Summarizer is a Generative AI application that analyzes student feedback and generates meaningful summaries to help faculty improve teaching quality.

Users: Faculty members and academic administrators.

Input: Student feedback CSV file.

Output:

- Average faculty and content ratings.
- Percentage of low ratings.
- Common feedback themes.
- Three strengths and three issues.
- Two actionable improvement suggestions.
 
Mandatory rules checklist

- [x] Accept CSV uploads.
- [x] Validate required columns.
- [x] Require at least 100 feedback records.
- [x] Calculate ratings using Pandas.
- [x] Use Groq API for AI analysis.
- [x] Validate AI-generated quotes against original comments.
- [x] Handle API errors and invalid responses.
- [x] Protect student privacy.
- [x] Allow Markdown summary downloads.

      

https://github.com/user-attachments/assets/6678d178-7b1c-4dfb-aa72-4a191485c94e




2. Dataset design
   
Dataset source: Synthetic dataset generated for this project.

Dataset size: 120 rows.

Columns:
Column	Description
response_id	Unique feedback ID
course	Course name
faculty_rating	Faculty rating (1–5)
content_rating	Content rating (1–5)
comment	Student feedback

Courses included:

- Python
- Java
- DBMS
- Operating Systems
- Computer Networks

3. System architecture and data flow
   
   <img width="605" height="476" alt="Screenshot 2026-12-07 125450" src="https://github.com/user-attachments/assets/01bb2b6c-6e42-4d34-9962-31fe7a1084fd" />

Step-by-step data flow

1. Faculty uploads the feedback CSV.
2. Streamlit displays a preview.
3. Pandas validates the dataset.
4. Pandas calculates rating averages and low-rating percentages.
5. Student names are removed and abusive comments are excluded before sending text to Groq.
6. Groq AI identifies feedback themes and generates a summary.
7. Python checks that every displayed example quote exists word-for-word in the original comments.
8. Streamlit displays the results and provides a Markdown download.

4. Components and tools
   
Component                            	Tool                       	Purpose

Frontend	                          Streamlit                 	User interface
Data processing	                    Pandas	                    CSV handling and calculations
Programming	                        Python	                    Application logic
AI provider	                        Groq	                      Generative AI analysis
AI model	                          openai/gpt-oss-120b	        Feedback summarization
API library	                        Groq Python SDK	            Connect to Groq
Environment	p                       ython-dotenv	              Load API key
Visualization	                      Streamlit charts	          Display feedback themes

5. AI versus Python responsibilities
   
Python / Pandas	                           Groq AI

Validate CSV	                     Identify feedback themes
Calculate averages	               Summarize strengths
Calculate low-rating percentage	   Identify common issues
Count feedback records	           Suggest improvements
Filter empty comments	             Generate natural-language summaries
Verify exact quotes	               Interpret student comments

6. Data structures
   
The main dataset is stored in a Pandas DataFrame.

PYTHON:
{
    "response_id": 1,
    "course": "Python",
    "faculty_rating": 4,
    "content_rating": 5,
    "comment": "The teaching was clear and helpful."
}

JSON:
{
  "themes": {
    "pace": 10,
    "clarity": 15,
    "examples": 12,
    "assessment": 8,
    "other": 5
  },
  "strengths": [],
  "issues": [],
  "action_points": []
}

7. Error handling
   
Error	                        Handling

Empty CSV	             Display error message
Missing columns	       Show missing column names
Invalid ratings  	     Reject invalid rating values
Empty comments	      Skip empty comments during AI analysis
Groq API failure	    Display API error and allow retry
Invalid AI JSON	      Handle parsing failure
Incorrect AI quote	  Remove quote if exact match fails
Missing API key     	Ask user to configure environment variable

8. Security and privacy
   
- Store API keys in .env.
- Never upload .env to GitHub.
- Remove student names before sending feedback to Groq.
- Exclude abusive comments from AI analysis.
- Do not upload real confidential student information.
- Send only the necessary columns and comment text to the AI.

9. Customized design choices and trade-offs
    
Design choice                	Alternative                	Recommendation
CSV upload                    	Database	           CSV for a small project
Groq API	                      Local LLM	           Groq for simpler integration
Streamlit	                        Flask	             Streamlit for quick development
Pandas	                    Manual calculations    	 Pandas for accuracy
JSON output	                    Plain text	         JSON for structured results

10. Architecture diagram

<img width="365" height="667" alt="Screenshot 2026-12-07 130520" src="https://github.com/user-attachments/assets/d336c265-3a32-4c0c-9f62-951730288e9d" />

11. Build order and estimated time

Step	               Task                            	Time

1	             Create project folder and files	     10 min
2	             Prepare feedback CSV	                 15 min
3	             Build Streamlit interface	           20 min
4	             Implement CSV validation	             20 min
5	             Implement Pandas calculations	       20 min
6	             Connect Groq API	                     25 min
7	             Implement AI summarization	           30 min
8	             Add quote validation	                 20 min
9            	 Add dashboard and download	           20 min
10	           Test and fix errors	                 30 min

12. Final project folder structure

    course_feedback_summarizer/
│
├── app.py
├── requirements.txt
├── README.md
├── .env
├── .env.example
├── test-log.md
│
├── data/
│   └── course_feedback.csv
│
└── prompts/
    └── feedback_summary.txt

13. Deployment

    Platform: Streamlit Community Cloud.
1. Upload the project to GitHub.
2. Connect the GitHub repository to Streamlit Cloud.
3. Select app.py as the main file.
4. Add GROQ_API_KEY in Streamlit App Secrets.
5. Deploy and test the live application.
