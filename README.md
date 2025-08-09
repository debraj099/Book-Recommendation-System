📚 Book Recommendation System
This project is a collaborative filtering-based book recommendation system built using the K-Nearest Neighbors (KNN) algorithm. It recommends books similar to a given book based on user ratings from the Book-Crossing dataset.

🚀 Features
Cleans and preprocesses raw CSV data (Books.csv, Users.csv, Ratings.csv).

Filters active users (with > 200 ratings) and popular books (with ≥ 50 ratings).

Creates a pivot table of book titles vs. users and ratings.

Uses KNN with cosine/brute-force similarity to find similar books.

Allows querying recommendations with a custom recommend_book() function.

📂 Dataset
This project uses the Book-Crossing Dataset (Books, Users, Ratings) from:
📌 Book-Crossing Dataset on Kaggle

Files required:

Books.csv — Book details (ISBN, title, author, publisher, year)

Users.csv — User details (ID, location, age)

Ratings.csv — User ratings for books

🛠 Installation
1️⃣ Clone this repository


git clone https://github.com/yourusername/book-recommendation-system.git
cd book-recommendation-system
2️⃣ Install dependencies


pip install numpy pandas scikit-learn scipy
3️⃣ Place dataset files (Books.csv, Users.csv, Ratings.csv) in the project folder.

📜 How It Works
1. Data Loading & Cleaning
Reads the CSV files using Pandas.

Keeps only necessary columns and renames them for consistency.

Filters active users (more than 200 ratings) to ensure better recommendations.

Filters popular books (at least 50 ratings).

2. Pivot Table Creation
Creates a pivot table with book titles as rows and users as columns.

Fills missing ratings with 0 to prepare for similarity calculation.

3. Model Training
Converts the pivot table to a sparse matrix for memory efficiency.

Uses NearestNeighbors from scikit-learn with the brute-force algorithm.

4. Recommendation Function

recommend_book('Animal Farm')
Example Output:


The suggestions for Animal Farm are:
Animal Farm
1984
Brave New World
Lord of the Flies
Fahrenheit 451
Of Mice and Men
📌 Example Usage

from recommendation import recommend_book

recommend_book('The Hobbit')
💡 Replace "The Hobbit" with any book title present in the dataset.

⚙️ Parameters You Can Adjust
User filter threshold: Change >200 in


x = ratings['user_id'].value_counts() > 200
Book popularity threshold: Change >=50 in

final_rating = final_rating[final_rating['number_of_ratings'] >= 50]
Similarity method: Modify algorithm='brute' in


model = NearestNeighbors(algorithm='brute')
to try other algorithms ('kd_tree', 'ball_tree', 'auto').

📌 Future Improvements
Add cosine similarity for better recommendation quality.

Deploy as a Flask or Streamlit web app.

Add user-based collaborative filtering in addition to item-based.

Allow fuzzy search for book titles.

🏷 License
This project is licensed under the MIT License — feel free to use and modify it.
