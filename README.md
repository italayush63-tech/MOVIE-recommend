# 🎬 Movie Recommender

Search for a movie and get similar ones, with posters and details.

**Live app:** https://movie-recommenderrrr.streamlit.app/
**API docs:** https://movie-recommend-e2xo.onrender.com/docs

> The free API server sleeps when idle, so the first load can take about a minute.

![App screenshot](Screenshot%2026-12-23%20054335.png)


## Features

- Trending movies on the home page
- Search by title keyword
- Movie details with posters from TMDB
- Similar movies using TF-IDF, plus genre-based suggestions

## Tech stack

Python, pandas, NumPy, scikit-learn, FastAPI, Streamlit, TMDB API, Render, Streamlit Community Cloud

## How it works

1. Movie text data is converted into TF-IDF vectors.
2. The vectors of the chosen movie are compared with all others to find the closest matches.
3. FastAPI serves the results and Streamlit displays them.

## Run locally

```bash
git clone https://github.com/italayush63-tech/MOVIE-recommend.git
cd MOVIE-recommend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file containing `TMDB_API_KEY=your_key`. To use the local API, set `API_BASE = "http://127.0.0.1:8000"` in `app.py`.

```bash
uvicorn main:app --reload   # terminal 1
streamlit run app.py        # terminal 2
```

## Credits

The application code is adapted from a YouTube tutorial's repository: ORIGINAL_REPO_LINK.

This product uses the TMDB API but is not endorsed or certified by TMDB.
