# healix-smart-companion
🤖 Healix AI Smart Companion – A self-monitoring health and fitness assistant built with Streamlit. Features personalized meal plans, workout routines, water intake tracking with 30-min reminders, AI-powered health chat, and weekly recommendations based on your activity history.
# Healix Smart Companion 🤖

**Healix AI Smart Companion** is a self-monitoring health and fitness assistant built with Streamlit. It helps users track their meals, workouts, water intake, and overall progress while providing AI-powered health advice and weekly personalized recommendations.

---

## **Features**

- 🥗 **Personalized Meal Plans**  
  Generate 7-day meal plans for Weight Loss, Weight Gain, or Maintenance with approximate daily calories.

- 💪 **Workout Generator**  
  Create 7-day personalized workout routines for Weight Loss, Weight Gain, Strength, or Flexibility, including beginner-friendly alternatives.

- 💧 **Water Tracker with Reminders**  
  Log daily water intake and receive popup + audible reminders every 30 minutes to stay hydrated.  
  Water suggestions are calculated based on your weight.

- 🗣 **AI Health Chat**  
  Ask questions about nutrition, workouts, calorie needs, and water intake. The AI gives personalized guidance.

- 📈 **Progress Tracker**  
  Upload CSV files to visualize weekly trends in weight, calories, and other fitness data.

- 📊 **Weekly Smart Suggestions**  
  AI analyzes your activity history and provides actionable recommendations for meals, workouts, water intake, and overall health improvements.

---

## **Demo Screenshot**
*(Add screenshots here by placing images in `/assets` folder or using external links)*

---

## **Installation**

1. Clone the repository:
```bash
Create a virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

Create a virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
git clone https://github.com/<your-username>/healix-smart-companion.git
cd healix-smart-companion

Install dependencies:

pip install -r requirements.txt

Add your OpenAI API key in Streamlit secrets:

Create a file .streamlit/secrets.toml with:

OPENAI_API_KEY = "sk-xxxxxxxxxxxxxxxxxxxxxxxx"

Running the App Locally
streamlit run app.py

Open the URL displayed in terminal (usually http://localhost:8501) to interact with Healix.

Deployment
Healix can be deployed on Streamlit Cloud:


Push your repository to GitHub.


Go to https://share.streamlit.io, log in, and click New app.


Select your GitHub repository, branch (main), and main file (app.py).


Add the OpenAI API key in Settings → Secrets.


Click Deploy and your app will be live with a public URL.



Project Structure
healix-smart-companion/
│
├─ app.py                # Main Streamlit app
├─ requirements.txt      # Dependencies
├─ healix_users.db       # SQLite database (optional)
├─ README.md             # Project documentation
└─ assets/               # Optional folder for images/screenshots


Dependencies


Python 3.10+


Streamlit


pandas


numpy


openai


streamlit-autorefresh



License
This project is licensed under the MIT License. See LICENSE for details.

Author
Iffat Nazir – GitHub Profile


---

If you want, I can also **write a ready-to-use `requirements.txt` and `.streamlit/secrets.toml` template** for you, so the repo is fully ready for deployment immediately.  

Do you want me to do that?





