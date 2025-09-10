# 📰 News App for Android

This is a News Application built with Kotlin that fetches the latest breaking news and topic-based articles using [NewsAPI.org](https://newsapi.org).  
I created this project as part of my journey to learn modern Android development practices like **MVVM**, **Retrofit**, **Coroutines**, and **Room**.

---

## ✨ Features

- View latest breaking news in real time
- Search news articles by keyword/topic
- Save favourite articles for offline reading
- Built-in Text Summarizer to condense articles offline
- Edit and manage saved summaries
- Pagination for smooth scrolling & efficient loading
- Swipe to delete saved articles/summaries
- Network check to alert the user if no internet is available

---

## ⚙️ Tech Stack

- Kotlin – primary language
- MVVM Architecture – clean and scalable structure
- Retrofit – API calls
- Room Database – offline saving & bookmarks
- Coroutines & LiveData – background operations
- RecyclerView + DiffUtil – efficient list rendering
- Glide – image loading

---

## 📸 Screenshots

| Breaking News | Search | Saved Articles |
|---------------|--------|----------------|
| <img height="400" src="https://github.com/Amal4m41/News-App/blob/master/screenshots/breakingNews.jpg"/> | <img height="400" src="https://github.com/Amal4m41/News-App/blob/master/screenshots/searchNews.jpg"/> | <img height="400" src="https://github.com/Amal4m41/News-App/blob/master/screenshots/savedNews.jpg"/> |

**More Screens & Features:**

- Article View
- Text Summarizer
- Saved Summaries
- Edit Summaries

*(GIF demos are also included in the repo.)*

---

## 🚀 Setup Instructions

1. **Clone this repo:**  
```bash
git clone https://github.com/aasthavastani/News-App.git
cd News-App
```

2. Get your free API key from NewsAPI.org
.

3. Add your API key in the project:

- Open Constants.kt (or api.properties if the project uses it)

- Replace the placeholder with your key:
```bash

const val API_KEY = "your_api_key_here"

````
4. Open the project in Android Studio, then Build → Run.

🔮 Future Enhancements

 - Add web scraping for direct text summarization from articles

 - Dark mode UI

 - Possible migration to Jetpack Compose in the future

👩‍💻 Author

Aastha Vastani

- GitHub: @aasthavastani

- LinkedIn: [Aastha Vastani](https://www.linkedin.com/in/aastha-vastani-a51669251)
