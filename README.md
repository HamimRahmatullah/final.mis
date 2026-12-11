# MealFinder — TheMealDB Search Project

A responsive meal-search webpage built with HTML, CSS, JavaScript, Bootstrap 5, and TheMealDB API.

## Run the project
1. Extract `MealFinder_Project.zip`.
2. Open the `mealdb_meal_finder` folder.
3. Open `index.html` in a modern browser.
4. Enter a meal name (for example: `chicken`, `pasta`, or `beef`), choose how many results to display, and click **Search**.

If your browser blocks API requests when opening a local file, run a small local server from this folder:
- VS Code: install/use the **Live Server** extension and select **Open with Live Server**.
- Python: run `python -m http.server 8000`, then visit `http://localhost:8000`.

## Requirements covered
- Uses `https://www.themealdb.com/api/json/v1/1/search.php?s=SEARCH_TERM`.
- Replaces the search term with the user's typed text (URL encoded).
- Displays meal ID, meal name/title, meal image, and cooking instructions.
- Asks how many results the user wants to see first.
- **Show All** displays the remaining meals returned by the API.
- A new search clears previous results and scrolls to the top.
- Includes a header and footer.
- Uses Bootstrap 5 and custom CSS for a responsive layout.

## API
TheMealDB: https://www.themealdb.com/
