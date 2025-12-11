# AI-Powered Telegram Chatbot with Natural Language SQL Queries (n8n Workflow)

This project is an AI-driven Telegram chatbot built using n8n, Google Gemini, and MySQL.  
Users can ask natural language questions, and the bot automatically:

1. Understands the user's intent  
2. Generates a safe SQL SELECT query  
3. Executes the query on a MySQL database  
4. Formats the SQL result  
5. Converts it into a human-friendly reply  
6. Sends the final message back through Telegram  

The workflow includes error handling, SQL safety validation, and Telegram-safe formatting.

---

## Features

- Natural language → SQL conversion using AI  
- Automatic intent detection  
- Safe SQL generation (SELECT-only)  
- MySQL query execution  
- AI-powered result explanation  
- Telegram bot integration  
- Error handling with friendly fallback messages  
- Prevention of markdown/HTML issues in Telegram  
- Modular and production-ready architecture  

---

## Workflow Overview

Main components of the workflow:

1. **Receive Telegram Message**  
2. **AI Intent Classifier**  
3. **Determine Query or Chat Mode (JavaScript)**  
4. **Is SQL Needed? (IF Node)**  
5. **Reply to User (Chat Response)**  
6. **Prepare SQL Prompt**  
7. **AI SQL Query Generator**  
8. **Run SQL Query**  
9. **Format Query Result (JavaScript)**  
10. **AI Result Explainer**  
11. **Send Final Answer to User**  
12. **Error Handling Nodes**

---

## Error Handling

Work in progress...

---

## Requirements

- n8n (self-hosted or cloud)  
- Google Gemini API Key  
- MySQL Database  
- Telegram Bot Token  
- Database schema stored in a Set Node  

---

# Workflow Preview

# Chat Bot Interface

## 1. Start Chat

<img src="./images/start.png" alt="start chat" 
style="height: 800px; width: auto;"
/>

## 2. Prompt for getting query results
<img src="./images/deletequery.png" alt="query prompt"
style="height: 800px; width: auto;"
/>

## 3. Preventing harm queries
<img src="./images/safequeryresponse.png" alt="harm query prevent"
style="height: 800px; width: auto;"
/>


# N8N workflow preview

## 1. Chat mode
<img src="./images/chatmode.png" alt="chat mode"/>

## 2. Query mode
<img src="./images/queryexecution.png" alt="query mode"/>