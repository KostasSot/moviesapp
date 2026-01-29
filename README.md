# 🎬 React Movie Search App

A modern, responsive movie search application built with **React**, **Vite**, and **Tailwind CSS**. It fetches movie data from the **TMDB API** and uses **Appwrite** to track search trends and display popular search terms.

## ✨ Features

- **Live Movie Search:** Real-time search using the TMDB API.
- **Debounced Search:** Optimizes API calls by waiting for the user to stop typing.
- **Trending Metrics:** Tracks user search terms using Appwrite backend.
- **Responsive Design:** Built with Tailwind CSS for a seamless mobile and desktop experience.
- **Modern UI:** Glassmorphism effects and clean data presentation.

## 🛠️ Tech Stack

- **Frontend:** React, Vite, Tailwind CSS
- **Backend (Baas):** Appwrite (Database for tracking metrics)
- **API:** The Movie Database (TMDB)

---

## 🚀 Getting Started

Follow these steps to set up the project locally.

### 1. Clone the Repository

```bash
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
cd your-repo-name

2. Install Dependencies
  npm install

3. Environment Variables
Create a .env.local file in the root directory and add the following keys:

Code snippet
VITE_TMDB_API_KEY=your_tmdb_api_key
VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id

⚙️ Backend Setup (Appwrite)This project uses Appwrite to store search analytics. Follow these exact steps to prevent errors.1. Create a Project & DatabaseGo to your Appwrite Console.Create a new Project.Navigate to Databases and click Create Database. (Name it whatever you like, e.g., MovieDB).2. Create the CollectionInside your database, click Create Collection.Name it SearchMetrics.Copy the Collection ID and paste it into your .env.local file as VITE_APPWRITE_COLLECTION_ID.3. Add Attributes (Columns)Go to the Attributes (or Columns) tab of your new collection and add these exact fields. Spelling matters!KeyTypeSizeRequiredDescriptionsearchTermString255YesStores the search querycountInteger-YesTracks how many times it was searchedmovie_idInteger-YesStores the TMDB Movie IDposter_urlURL-YesLink to the movie poster image4. Update Permissions (Crucial!)By default, new collections are private. You must allow users to write to the database.Go to the Settings tab of your collection.Scroll down to Permissions.Click + Add Role and select Any.Check the following boxes:[x] Create[x] Update[x] Read (Optional, if you want to display trending items)Click Update to save.🎥 TMDB API SetupCreate a free account at The Movie Database.Go to your account settings -> API.Generate an API Key.Paste the key into .env.local as VITE_TMDB_API_KEY.🏃‍♂️ Run the ProjectBashnpm run dev
Open http://localhost:5173 to view it in your browser.
