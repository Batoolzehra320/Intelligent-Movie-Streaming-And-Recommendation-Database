# 🎬 IMSR-DB — Intelligent Movie Streaming & Recommendation Database

**An intelligent movie discovery and recommendation platform that enhances the movie-browsing experience through personalized recommendations, mood-based discovery, and an AI-powered chatbot.**

## 📌 Overview

IMSR-DB (Intelligent Movie Streaming & Recommendation Database) is a web-based movie platform designed to provide users with an interactive and personalized movie discovery experience.

The system integrates a structured MySQL database with intelligent recommendation techniques to help users explore movies based on their interests, preferences, ratings, and moods.

With features such as personalized recommendations, watchlists, favourites, movie ratings, and CineBot, IMSR-DB aims to make movie discovery smarter and more engaging.

## ✨ Key Features

### 🔐 User Authentication & Management
- User registration and login.
- Secure password hashing.
- Role-based access for users and administrators.
- Admin dashboard for managing the platform.

### 🎥 Movie Discovery
- Browse and explore movies.
- Display movie posters and details using TMDB API integration.
- Access available movie trailers.
- Discover movies through an organized movie database.

### 🧠 Intelligent Movie Recommendation
- Content-based movie recommendation system.
- TF-IDF vectorization for representing movie-related textual information.
- Cosine similarity to identify movies with similar characteristics.
- Personalized movie suggestions based on movie preferences.

### ❤️ Personalization & User Engagement
- Add movies to favourites.
- Maintain a personal watchlist.
- Track previously watched movies.
- Rate movies and record user preferences.
- Mood-based movie discovery through mood sessions.

### 🤖 CineBot — Movie Assistant
- An integrated chatbot named CineBot.
- Helps users explore and discover movies.
- Enhances interaction with the movie recommendation platform.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS |
| Backend | Python, Flask |
| Database | MySQL |
| Database Connectivity | PyMySQL |
| Authentication | Werkzeug |
| Machine Learning | Scikit-learn |
| Recommendation Algorithm | TF-IDF & Cosine Similarity |
| External API | TMDB API |
| HTTP Requests | Requests |

## 🗄️ Database Design

The project uses a relational MySQL database named `stream_db`.

Major database tables include:

- `users` — Stores user account information.
- `favourites` — Maintains users' favourite movies.
- `watchlist` — Stores movies users intend to watch.
- `watch_history` — Tracks previously watched movies.
- `ratings` — Records movie ratings.
- `mood_session` — Maintains mood-based discovery sessions.
- `chat_log` — Stores CineBot conversation records.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <project-folder>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install Flask PyMySQL requests scikit-learn
```

### 4. Configure MySQL

- Install and start MySQL Server.
- Create a database named `stream_db`.
- Configure the database credentials in the project.
- Import or execute the project's SQL schema to create the required tables.

### 5. Configure TMDB API

Obtain a TMDB API key and configure it in the appropriate project configuration file.

### 6. Run the Application

```bash
python app.py
```

Open the local application URL displayed in your terminal.

## 🧮 Recommendation Methodology

IMSR-DB implements a content-based recommendation approach using two major techniques:

**1. TF-IDF (Term Frequency-Inverse Document Frequency)**

Converts textual movie information into numerical feature representations, allowing the system to identify meaningful similarities between movies.

**2. Cosine Similarity**

Measures the similarity between movie feature vectors and helps identify movies with similar content.

Together, these techniques enable the platform to generate relevant movie recommendations based on content similarity.

## 🎯 Project Objectives

- Develop an intelligent and user-friendly movie discovery platform.
- Implement a content-based recommendation engine.
- Integrate machine learning techniques into a database-driven web application.
- Provide personalized movie management features.
- Combine database management, web development, and intelligent systems in one platform.

## 🚀 Future Enhancements

- Hybrid recommendation using collaborative filtering.
- Improved conversational capabilities for CineBot.
- More advanced mood-aware recommendations.
- Enhanced user preference analysis.
- Additional movie discovery and filtering options.

## 👩‍💻 Project Information

**Project Name:** Intelligent Movie Streaming & Recommendation Database (IMSR-DB)

**Database:** stream_db

**Category:** Web Development | Database Management | Machine Learning | Recommendation Systems

---

*Built to make movie discovery more intelligent, personalized, and engaging.*
