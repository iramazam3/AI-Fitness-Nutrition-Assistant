# AI Fitness and Nutrition Assistant

## Overview

The AI Fitness and Nutrition Assistant is an intelligent health and wellness application that generates personalized workout and nutrition recommendations based on a user's goals, profile information, and fitness knowledge sources.

The system combines Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), memory systems, and external fitness APIs to provide tailored recommendations while incorporating safety checks and user preferences.

---

## Features

* Personalized workout recommendations based on fitness goals
* Customized meal and nutrition suggestions
* BMI calculation and health profile analysis
* Daily calorie estimation and target calorie recommendations
* Long-term memory for storing user preferences and restrictions
* Short-term conversational memory
* Retrieval-Augmented Generation (RAG) using fitness and nutrition documents
* Integration with external exercise and nutrition APIs
* Safety checks for potentially harmful diet or fitness requests

---

## System Architecture

![Architecture Diagram](docs/architecture.png)

---

## Technologies Used

### Artificial Intelligence

* Google Gemini 2.5 Flash
* LangChain

### Vector Database & Retrieval

* FAISS
* Sentence Transformers

### APIs

* ExerciseDB API
* Calorie Ninjas API
* Spoonacular API

### Python Libraries

* LangChain
* PyPDF
* Requests
* Python Dotenv

---

## Project Structure

```text
AI-Fitness-Nutrition-Assistant/
│
├── fitness_assistant.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── data/
│   ├── WHO_Guidelines.pdf
│   ├── USDA_Guidelines.pdf
│   └── Workout_Plan.pdf
│
└── docs/
    ├── architecture.png
    ├── sample_output.png
    └── sample_output.pdf
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/iramazam3/AI-Fitness-Nutrition-Assistant.git
cd AI-Fitness-Nutrition-Assistant
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using the provided `.env.example` template.

---

## Environment Variables

Create a `.env` file and add your API keys:

```env
GOOGLE_API_KEY=your_google_api_key
EXERCISE_DB_API=your_exercise_db_key
SPOONACULAR_API=your_spoonacular_key
API_NINJA_KEY=your_api_ninja_key
```

---

## Example Workflow

1. User provides fitness goal
2. User profile information is collected
3. BMI and calorie targets are calculated
4. Fitness knowledge is retrieved from documents
5. Workout recommendations are generated
6. Nutrition recommendations are generated
7. A personalized fitness report is returned

---

## Sample Output

![Sample Output](docs/sample_output.png)

A complete example report is available in:
- docs/sample_output.pdf

---

## Future Improvements

* Streamlit web interface
* Mobile application integration
* User authentication
* Progress tracking dashboard
* Exercise video recommendations
* Cloud deployment

---

## Project Background

This project was developed as part of GenAI coursework exploring Large Language Models, Retrieval-Augmented Generation (RAG), memory systems, and multi-agent AI applications.

---

## Author

**Iram Azam**

M.S. Computer Information Technology

Purdue University