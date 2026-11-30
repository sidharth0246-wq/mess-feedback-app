# Mess Feedback App

A web app where students review the food they eat in the university mess, so the mess can find and fix the dishes and portions that cause food waste.

**Course:** Computational Thinking and Programming
**Author:** Sidharth Dahiya

## The Problem

Food is wasted in our mess at every stage:

- The kitchen cooks more food than students actually eat.
- Students leave uneaten food on their plates, which ends up at the soiled-plates area.
- Nobody records which dishes students dislike, which portions are too big, or why food is left, so nothing gets fixed.

## The Solution

Students give quick, anonymous reviews. The app stores them, analyzes them, and shows the mess manager which dishes cause the most waste, along with advice on what to do about each one.

## Features

**Student review form**
- Choose the meal (breakfast, lunch or dinner) and the dish
- Rate the taste from 1 to 5
- Say if the portion was too little, just right or too much
- Say how much food was left on the plate
- Give the reason for leaving food (bad taste, too salty or oily, served too much, cold, stale, not hungry, other)
- Add an optional suggestion

**Manager dashboard** (password protected)
- Total reviews, average taste and estimated share of food left on plates
- Dishes ranked from worst to best by taste and leftovers
- Reasons students leave food, and a comparison by meal
- Automatic advice for each dish:
  - Low taste and high leftovers: review the recipe
  - Many say the portion is too much: serve a smaller portion
  - Popular and fully eaten: keep it as it is
- Recent student suggestions
- Buttons to load and clear demo data

## Computational Thinking Used

- **Decomposition:** the problem is split into collecting reviews, storing them, analyzing them and showing results.
- **Pattern recognition:** the analysis finds patterns in the reviews, such as which dishes and reasons cause the most waste.
- **Abstraction:** leftover food is estimated from the student's answer instead of being weighed.
- **Algorithms:** simple rules turn the review data into advice for the manager.

## How to Run

You only need Python 3. Nothing else has to be installed.

1. Download this repository.
2. Open a terminal in the project folder.
3. Run:
   ```
   python mess_feedback_app.py
   ```
   (On some computers the command is `python3`.)
4. Open these links in your browser:
   - Student form: http://localhost:8000
   - Manager dashboard: http://localhost:8000/admin (default password: `admin123`)

To let other students on the same WiFi use it, share `http://<your-computer-IP>:8000`.

To see the dashboard filled in, log in as the manager and click **Load demo data**. This adds 300 fake reviews for demonstration. **Clear demo data** removes them.

## Project Files

| File | What it does |
|---|---|
| `mess_feedback_app.py` | The full app: database, review form, analytics and manager dashboard |
| `mess_food_waste.py` | Extra analysis script that simulates waste data and shows charts (needs `pandas`, `numpy`, `matplotlib`) |
| `mess_reviews.db` | Created automatically when the app runs; stores the reviews |

## Technologies

- Python 3
- `http.server` for the web server
- `sqlite3` for the database
- HTML and CSS for the pages

## Customizing

- Edit the `MENU` dictionary at the top of `mess_feedback_app.py` to match the mess's real dishes.
- Change `ADMIN_KEY` to set a different admin password.

## Limitations

- Leftover amounts are students' own estimates, not measured weights.
- Reviews are anonymous, so one student could submit several.
- The admin password is stored as plain text, which is fine for a project but not for real deployment.
- The app runs on one computer. A real rollout would need hosting.

