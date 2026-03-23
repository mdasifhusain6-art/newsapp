# 📰 Flutter News App - API Integration

A beautiful, responsive Flutter application that fetches and displays live top news headlines from the US. The app features a modern UI with a highlighted 'Latest News' banner and sleek news cards for subsequent articles.

## 🚀 Features

- **Live API Data Fetching**: Retrieves real-time top headlines.
- **Custom UI**: Features a dynamic, premium headline banner for the latest news.
- **Error Handling**: Graceful error screens and actions for network issues.
- **Graceful Fallback**: Smart placeholder UI for missing or broken article images.

## 🛠️ Technical Implementation (JSON Parsing)

This app utilizes the `http` package to execute asynchronous network requests. The raw JSON data returned by the API is efficiently parsed into strongly-typed Dart objects. 

- **Data Model**: The data is mapped using the `Article` model class, which includes a factory method `fromJson` to safely parse the JSON map and assign robust default values.
- **State Management**: The UI is built around a `FutureBuilder`, providing smooth transitions across states. It dynamically renders a `CircularProgressIndicator` while data is loading, shows a clean error message if the fetch fails, and perfectly renders the custom `ListView.builder` upon a successful API response.

## 🔗 API Used
This project is powered by [NewsAPI](https://newsapi.org/).

## 📸 Media Showcase

Check out the app in action:

- [Screenshot 1](https://drive.google.com/file/d/1fbnGW0sxQ_mKW_nS0Bcd366ssxj8VXgM/view?usp=drive_link)
- [Screenshot 2](https://drive.google.com/file/d/1eJ5_hho4F4UvP-u5qWD7UYSymkapF8-C/view?usp=drive_link)
- [Screenshot 3](https://drive.google.com/file/d/1omAeV9jo0jbyKiv30jk88-6GukDZCbpO/view?usp=drive_link)

🎥 [Watch App Review Video](https://drive.google.com/file/d/1k4zga8UG7g9K-wKTeTdGZk9wG594-oTa/view?usp=drive_link)

---

**Develop by **: Md Asif Husain
