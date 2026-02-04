MOVIE RECOMMENDATION SYSTEM- NLP

Using Item-Based Collaborative Filtering and K-Nearest Neighbors

Project Overview
This project implements an intelligent movie recommendation system using Item-Based Collaborative Filtering and the K-Nearest Neighbors (KNN) algorithm. The system analyzes user ratings patterns to recommend the top 10 similar movies when a user searches for a specific movie. By leveraging cosine similarity metrics, the system identifies movies with similar rating patterns across users, providing personalized recommendations.

Key Features
•	Recommends top 10 similar movies based on user preferences
•	Item-based collaborative filtering approach for accurate recommendations
•	KNN algorithm with cosine similarity metric for efficient computation
•	Handles sparse data using compressed sparse row (CSR) matrices
•	Fast and scalable recommendation engine

Technologies and Libraries

Category	Technology/Library
Language	Python 3.x
Data Processing	Pandas, NumPy
Machine Learning	Scikit-learn (KNN), SciPy (Sparse Matrices)
Visualization	Matplotlib, Seaborn
Environment	Jupyter Notebook

Dataset Information

The project uses two primary datasets:

1. Movies Dataset (movies.csv)
•	movieId: Unique identifier for each movie
•	title: Movie title with release year
•	genres: Movie genres (not used in collaborative filtering)

2. Ratings Dataset (ratings.csv)
•	userId: Unique identifier for each user
•	movieId: Links to the movies dataset
•	rating: User ratings (typically 0.5 to 5.0 scale)
•	timestamp: Time when rating was given


Methodology

Item-Based Collaborative Filtering
The system uses item-based collaborative filtering, which focuses on finding similarities between movies based on user rating patterns. Unlike user-based filtering, this approach is more scalable and stable as item relationships change less frequently than user preferences.

Key Steps:
1.	Data Preprocessing: Merge movies and ratings datasets on movieId
2.	Data Filtering: Filter movies and users based on minimum rating thresholds to reduce noise
3.	Pivot Table Creation: Create a user-item matrix with users as rows and movies as columns
4.	Sparse Matrix Conversion: Convert to CSR format for memory efficiency
5.	KNN Model Training: Train KNN with cosine similarity metric


K-Nearest Neighbors (KNN) Algorithm
The KNN algorithm is configured with the following parameters:
•	Metric: Cosine similarity (faster and more suitable than Pearson correlation)
•	Algorithm: Brute force (examines all possibilities for small to medium datasets)
•	Neighbors: 20 nearest neighbors (returns top 10 after excluding the query movie)
•	n_jobs: -1 (uses all available CPU cores for parallel processing)


Implementation Details

Recommendation Function

The get_movie_recommendation() function performs the following operations:
6.	Movie Search: Searches for the movie in the database using partial string matching
7.	Validation: Checks if the movie exists in the dataset
8.	Index Retrieval: Gets the movie index from the user-item matrix
9.	KNN Query: Finds the k-nearest neighbors using the trained model
10.	Sorting: Sorts results by similarity distance (lower is more similar)
11.	Output: Returns top 10 movies with their titles and similarity distances


Project Structure
movie-recommendation-system/
├── Task_02_Movie_recommendation_system.ipynb
├── movies.csv
├── ratings.csv
└── README.docx

Installation and Setup
Prerequisites
•	Python 3.7 or higher
•	Jupyter Notebook or JupyterLab

Required Libraries
Install the required Python libraries using pip:
pip install numpy pandas matplotlib seaborn scikit-learn scipy
Or install from the requirements file:
pip install -r requirements.txt
Usage Instructions

Running the Notebook
12.	Launch Jupyter Notebook in the project directory
13.	Open Task_02_Movie_recommendation_system.ipynb
14.	Run all cells sequentially to load data, train the model, and generate recommendations
15.	Use the get_movie_recommendation() function with a movie name to get recommendations

Example Usage
get_movie_recommendation('Iron Man')
Output: Top 10 similar movies with similarity scores
Results and Performance


Model Performance
•	Fast recommendation generation using sparse matrix operations
•	Efficient memory usage with CSR matrix format
•	Scalable to large datasets with parallel processing
•	Accurate recommendations based on user rating patterns

Output Format
For each query, the system returns:
•	Movie title
•	Similarity distance (lower values indicate higher similarity)
•	Ranked list of 10 most similar movies


Future Enhancements
•	Implement hybrid recommendation combining collaborative and content-based filtering
•	Add genre-based filtering options
•	Develop a web interface for user-friendly interactions
•	Incorporate deep learning models for improved accuracy
•	Add real-time user feedback mechanism
•	Implement matrix factorization techniques (SVD, ALS)


Challenges and Solutions

Challenge	Solution
Sparse data with many missing ratings	Used CSR sparse matrix format to efficiently handle missing values
Memory constraints with large datasets	Implemented sparse matrices and filtered low-frequency items
Cold start problem for new movies	Future enhancement: hybrid approach combining content features
Computational efficiency for real-time recommendations	Used brute force KNN with parallel processing (n_jobs=-1)


Conclusion
This movie recommendation system successfully demonstrates the application of item-based collaborative filtering using the K-Nearest Neighbors algorithm. The system efficiently processes user rating data to provide personalized movie recommendations with high accuracy. The use of cosine similarity and sparse matrix operations ensures both performance and scalability, making it suitable for deployment in real-world applications.
The project showcases the power of NLP and machine learning techniques in building intelligent recommendation systems that enhance user experience through personalized content discovery.


Contact and Support

For questions, suggestions, or collaboration opportunities, please feel free to reach out:
•	Email: pradheepraane@gmail.com
•	GitHub: github.com/pradheepraane

License
This project is available for educational and non-commercial use. Please provide appropriate attribution when using or referencing this work.

Acknowledgments
•	MovieLens dataset providers
•	Scikit-learn and SciPy development teams
•	Open-source community for valuable resources and documentation
Movie Recommendation System | NLP Project
