# 🎬 React Movie App

A simple modern, responsive movie discovery application built with **React** and **Tailwind CSS**. This app leverages the **TMDB (The Movie Database) API** to provide users with a seamless way to browse and search for their favorite films.

## 📸 Project Preview

| Home Page | Search & Loading | Search Results |
| :---: | :---: | :---: |
| ![Home Page](screenshots/home-page.png) | ![Loading State](screenshots/search-loading.png) | ![Search Results](screenshots/search-results.png) |


## 🚀 Features

* **Real-time Search:** Instantly query thousands of movies via the TMDB API.
* **Tailwind Styling:** A fully custom, dark-mode interface built using utility-first CSS.
* **Dynamic Loading States:** Visual feedback (loading spinners/icons) while fetching data.
* **Modern Layout:** Clean, grid-based movie cards displaying ratings, language, and release years.
* **Responsive Design:** Optimized for various screen sizes using Tailwind's responsive modifiers.

## 🛠️ Tech Stack

* **Frontend:** [React.js](https://reactjs.org/)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/)
* **API:** [TMDB API](https://www.themoviedb.org/documentation/api)

---

## 📦 Getting Started

### Prerequisites
* Node.js (v18 or higher recommended)
* A TMDB API Key

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/hishamthajudheen/movie-app.git](https://github.com/hishamthajudheen/movie-app.git)
    cd movie-app
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env` file in the root directory and add your TMDB API token:
    ```env
    VITE_TMDB_API_KEY=your_api_key_here
    ```
    *(Note: Use `REACT_APP_` prefix if you are using Create React App instead of Vite)*

4.  **Run the application:**
    ```bash
    npm run dev
    ```

---

## 🎨 UI Showcase

The application uses a deep aesthetic inspired by modern streaming platforms:

* **Hero Section:** Features a visually striking header with overlapping movie posters.
* **Interactive Cards:** Styled with Tailwind's `hover:scale-105` transitions for a premium, tactile feel.
* **Typography:** Uses a clear hierarchy with `text-slate-400` and `font-bold` utilities for readability.
* **Search Bar:** Integrated with custom focus rings and glassmorphism effects.

---

## 🛣️ Future Enhancements

- [ ] Add **Infinite Scroll** for the movie grid.
- [ ] Create a **Trending Now** horizontal carousel.
- [ ] Implement a **Favorites** list using `localStorage`.
- [ ] Detailed movie view with cast information and trailers.

## 📄 License
Distributed under the MIT License.
