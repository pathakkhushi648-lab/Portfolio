# Data Analytics, AI & Machine Learning Portfolio

**Data Analytics | Python | SQL | MySQL | Power BI | Advanced Excel | Machine Learning | Deep Learning | Generative AI | Streamlit**

Welcome to my Data Analytics and AI & Machine Learning project portfolio. This repository highlights my work in data analysis, data visualization, machine learning, deep learning, natural language processing, retrieval-augmented generation (RAG), and AI-powered applications.

## About

I am interested in building practical Data Analytics, Artificial Intelligence, and Machine Learning applications and learning how data and intelligent models can solve real-world problems.

My project work includes data cleaning, exploratory data analysis, business intelligence dashboards, text classification, document question-answering, sentiment analysis, and AI-powered study assistance.

I enjoy working with data, identifying meaningful patterns, solving analytical problems, and transforming raw information into actionable business insights.

## Technical Skills & Tools

### Data Analytics
- **Programming:** Python
- **Database:** SQL, MySQL
- **Data Handling:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Power BI
- **Spreadsheet Analysis:** Advanced Excel
- **Data Analytics:** Data Cleaning, Exploratory Data Analysis (EDA), Data Interpretation
- **Business Intelligence:** Power BI Dashboards, Interactive Visualizations

### AI & Machine Learning
- **Machine Learning / Deep Learning:** Scikit-learn, TensorFlow / Keras, PyTorch
- **NLP:** Text preprocessing, tokenization, embeddings, sentiment analysis
- **Deep Learning Models:** ANN, RNN, LSTM, Stacked LSTM, GRU
- **Generative AI / RAG:** LangChain, Retrieval-Augmented Generation, Chroma Vector Database, Prompt Engineering
- **AI Application Development:** Streamlit
- **Models and Services:** Gemini, Groq, Hugging Face

### Tools and Platforms
- Streamlit
- Google Colab
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

---

# Featured Data Analytics Projects

### 1. Customer Churn Analysis

**Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn

**Overview:**

A data analysis project focused on understanding customer churn patterns and identifying factors that influence customer retention.

**Key Features:**
- Analyzes customer information and subscription data.
- Performs data cleaning and preprocessing.
- Explores customer behavior and churn patterns.
- Identifies important factors associated with customer churn.
- Creates visualizations to communicate analytical findings.

**Concepts demonstrated:** Exploratory Data Analysis, customer behavior analysis, data visualization, and business insights.

---

### 2. Flipkart Sales Dashboard

**Technologies:** Power BI, Excel, Data Visualization

**Overview:**

An interactive sales dashboard designed to analyze sales performance and understand business trends using Flipkart sales data.

**Key Features:**
- Analyzes sales and product information.
- Presents important sales performance indicators.
- Explores product and sales trends.
- Uses interactive charts and filters.
- Displays business information through an organized dashboard.

**Concepts demonstrated:** Business Intelligence, dashboard development, sales analysis, and data visualization.

---

### 3. Taxi Revenue Optimization Analysis

**Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn

**Overview:**

A data analytics project focused on analyzing taxi booking and revenue data to understand business performance and identify opportunities for revenue optimization.

**Key Features:**
- Analyzes taxi trip and revenue information.
- Performs data cleaning and exploratory analysis.
- Examines booking and revenue patterns.
- Identifies trends in taxi business performance.
- Presents findings through visualizations.

**Concepts demonstrated:** Revenue analysis, exploratory data analysis, business analytics, and data-driven decision-making.

---

### 4. Amazon Prime Video Dashboard

**Technologies:** Power BI, Excel, Data Visualization

**Overview:**

An interactive dashboard developed to explore Amazon Prime Video content and understand trends in movies and television shows.

**Key Features:**
- Analyzes movies and TV show datasets.
- Explores content distribution by genre.
- Examines content by country and release year.
- Presents movie and TV show statistics.
- Creates interactive visualizations using Power BI.

**Concepts demonstrated:** Data visualization, dashboard development, content analysis, and business intelligence.

---

# Featured AI & Machine Learning Projects

### 1. Campus Knowledge Assistant — RAG Chatbot

**Technologies:** Python, Streamlit, LangChain, Chroma, Hugging Face Embeddings, Groq, PyPDF

**Overview:**

A document-based question-answering assistant designed to answer questions using information retrieved from uploaded college or campus PDF documents.

**Key Features:**
- Loads and processes PDF documents.
- Splits document text into smaller chunks for retrieval.
- Creates vector embeddings and stores them in Chroma.
- Retrieves relevant document sections for a user's question.
- Generates answers grounded in the retrieved context.
- Provides a Streamlit interface for asking questions.

**Concepts demonstrated:** Retrieval-Augmented Generation (RAG), document loading, text chunking, embeddings, vector search, and LLM integration.

### 2. Smart Study Buddy — AI Learning Assistant

**Technologies:** Python, Streamlit, Google Gemini API

**Overview:**

An AI-powered study assistant designed to help learners work with study topics and learning material.

**Key Features:**
- Generates topic explanations.
- Helps create study notes.
- Generates practice multiple-choice questions (MCQs).
- Creates interview-style questions for revision.
- Uses a Streamlit interface to interact with the AI model.

**Concepts demonstrated:** Generative AI, prompt engineering, LLM API integration, and building interactive AI applications.

### 3. Sentiment Analysis Using Deep Learning

**Technologies:** Python, TensorFlow / Keras, RNN, LSTM, Stacked LSTM, GRU

**Overview:**

A text classification project that analyzes movie reviews and predicts whether the sentiment is positive or negative.

**Dataset:** IMDB Movie Reviews dataset containing 50,000 reviews.

**Models explored:**
- Artificial Neural Network (ANN) baseline
- Simple Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)
- Stacked LSTM
- Gated Recurrent Unit (GRU)

**Key Steps:**
- Text cleaning and preprocessing.
- Tokenization and sequence padding.
- Training and evaluating multiple deep learning architectures.
- Comparing model performance.
- Reviewing training curves and evaluation visualizations.

**Concepts demonstrated:** Natural Language Processing, sequence modelling, recurrent neural networks, sentiment classification, and model evaluation.

---

## Internship Experience

**Python Intern – Patel Web Solution**

**Key Responsibilities:**
- Worked with datasets using Python.
- Performed data cleaning and exploratory data analysis.
- Identified meaningful patterns and business trends.
- Created visualizations for reporting and decision-making.
- Developed analytical and problem-solving skills.

---

## Repository Structure

You can organize your GitHub portfolio like this:

```text
Data-Analytics-AI-ML-Portfolio/
│
├── README.md
│
├── Data-Analytics-Projects/
│   ├── Customer-Churn-Analysis/
│   ├── Flipkart-Sales-Dashboard/
│   ├── Taxi-Revenue-Optimization/
│   └── Amazon-Prime-Video-Dashboard/
│
└── AI-ML-Projects/
    ├── Campus-Knowledge-Assistant/
    │   ├── app.py
    │   ├── requirements.txt
    │   └── project screenshots/
    │
    ├── Smart-Study-Buddy/
    │   ├── app.py
    │   ├── requirements.txt
    │   └── project screenshots/
    │
    └── Sentiment-Analysis-Deep-Learning/
        ├── DL_PR5.ipynb
        ├── IMDB Dataset.csv
        └── project screenshots/
```

*This is a suggested folder structure. Add the actual files and screenshots for each project when you upload them.*

## How to Run the Projects

### Python Projects

1. Clone the repository.
2. Open the required project folder in your terminal.
3. Install the required dependencies.
4. Open notebooks using Jupyter Notebook or Google Colab.

Example:

```bash
git clone YOUR_REPOSITORY_URL
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

### Streamlit Projects

For a project that includes an `app.py` and `requirements.txt`:

```bash
cd Campus-Knowledge-Assistant
pip install -r requirements.txt
streamlit run app.py
```

Configure the required API key securely.

Do not upload API keys or secrets to GitHub. Store them in environment variables or Streamlit secrets.

### Power BI Projects

Download the `.pbix` project file and open it using Power BI Desktop.

---

## Connect

- **GitHub:** https://github.com/pathakkhushi648-lab
- **LinkedIn:** https://www.linkedin.com/
- **Streamlit Apps:** https://share.streamlit.io/user/pathakkhushi648-lab
- **Email:** pathakkhushi648@gmail.com
- **Location:** Ahmedabad, Gujarat, India

---

Thank you for visiting my Data Analytics and AI & Machine Learning Portfolio!

*I am continuously learning, exploring new technologies, and building practical projects to strengthen my skills in Data Analytics, Artificial Intelligence, and Machine Learning.*
