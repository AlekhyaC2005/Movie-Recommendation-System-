# Movie-Recommendation-System-

# 🎬 Movie Recommender System (Content-Based)

This project is a **content-based movie recommender system** built with:
- **Python**
- **Pandas & NumPy** for data handling
- **Scikit-learn** for feature extraction & similarity
- **Streamlit** for web UI
- **TMDB API** for fetching movie posters

---

## 🚀 Features
- Enter or select a movie title
- Get **Top 5 recommended movies** based on similarity
- View **movie posters** fetched via TMDB API
- Simple and interactive **web interface**

---

## 📂 Project Structure
📁 movie_recommender/
│── tmdb_5000_movies.csv
│── tmdb_5000_credits.csv
│── main.py
│── README.md
│── requirements.txt


## ⚙️ Requirements
Create a file `requirements.txt` with the following:

pandas
numpy
scikit-learn
streamlit
requests

yaml
Copy code

---

## 🛠️ Setup Instructions
1. Clone this repo / copy the files
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
Run the Streamlit app:

bash
Copy code
streamlit run main.py
Open the link in your browser (usually http://localhost:8501)

🔑 TMDB API Key
Sign up at TMDB

Get an API key

Replace in fetch_poster() function:

python
Copy code
api_key = "YOUR_API_KEY"
📊 How it Works
Data Preprocessing

Merge movies & credits dataset

Extract important fields (genres, keywords, cast, crew)

Create combined "tags" column

Feature Extraction

Use CountVectorizer to convert tags into vectors

Compute cosine similarity between movies

Recommendation

Pick top 5 most similar movies

Display movie names + posters
