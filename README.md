# streamlit-data-chat

### Description
Python Streamlit web application that lets you chat with your data. Upload a CSV or XLSX file and ask questions in natural language; the app uses an LLM-powered agent to answer using your data.

The app uses Streamlit for the UI, pandas for data handling, and LangChain (with the OpenAI API) to run a Pandas DataFrame agent. You load your API key via environment variables, upload a file, and get a data preview plus a chat interface to query it.

### App V3 Improvements
1. API key via .env (e.g. `OPENAI_API_KEY`).
2. Improved prompt for the agent, including prior chat context.
3. Improved CSS.
4. CSV and XLSX support.
5. LLM temperature slider.

### App V3 Screenshot
![image](https://github.com/logicblocker/streamlit-data-chat/assets/87671757/51e20a6f-bc16-4cdb-bd9e-75c6b9f0bd42)

### App V2 Improvements
Conversational memory and continuous chat instead of single Q&A.

### Example Screenshots App V2
![image](https://github.com/logicblocker/streamlit-data-chat/assets/87671757/2ca0d05b-3eff-48fc-8426-237634bc9661)

### Example Screenshots App V1
![image](https://github.com/logicblocker/streamlit-data-chat/assets/87671757/d80e6c6c-7afa-4c13-9b7c-57f8817b6515)

### Contact
- **Username:** [logicblocker](https://github.com/logicblocker)
- **Email:** saint.seiya.0223@gmail.com
