Movie Data Analysis with Hadoop MapReduce and Apache Pig


This project analyzes the Movies 25M dataset, a large collection of movie-related data including ratings, genres, and user tags, to derive insights into movie popularity, user behavior, and content associations. The analysis was performed using Hadoop MapReduce for parallel processing and Apache Pig for high-level scripting.





Dataset
The analysis uses the Movies 25M dataset, which includes several files stored in the 

/user/Panchami HDFS path. The input files are:


ratings.csv: Contains user ratings on a 5-star scale, with fields for userId, movieId, rating, and timestamp.

tags.csv: Contains user-generated tags for movies, with fields for userId, movieId, tag, and timestamp.

movies.csv: Contains movie details, including movieId, title, and genres. Genres are separated by pipe characters (

|).

genome-scores.csv: Contains movie-tag relevance data with fields for movieId, tagId, and relevance.

Analyses Performed
1. Genre Average Ratings

This analysis calculated the average rating for each genre to identify the most popular genres based on user feedback.




Tools: Hadoop MapReduce (3 mappers, 2 reducers).


Process:

The first mapper-reducer pair joined the 

movies and ratings datasets using movieId as the foreign key.


The second mapper-reducer pair aggregated ratings for each genre and computed the average ratings.


Time Taken: 107.59 seconds.

2. Genre Rating Title Analysis

This analysis sorted movies within each genre based on their average rating and title.


Tools: Hadoop MapReduce (3 mappers, 2 reducers).



Process:

The first mapper-reducer pair joined the 

movies and ratings datasets to get genre-rating-title combinations.


A secondary sorting step was performed to sort genres in ascending order, ratings in descending order, and titles alphabetically.


Time Taken: 38 seconds.

3. User Bias for Movies

This analysis determined user biases by comparing individual user ratings to the average movie rating.



Tools: Hadoop MapReduce (2 mapper-reducer pairs).


Process:

The first mapper-reducer pair calculated the average rating for each movie.

The second mapper-reducer pair compared user ratings to the average ratings to calculate deviations and classify user bias (high, low, or neutral).



Time Taken: 75 seconds.

4. Top 2 Movies Per Genre

This analysis identified the top two most popular movies within each genre based on title frequency.


Tools: Hadoop MapReduce (Top-10 filtering pattern).



Process:

Movie titles were counted per genre.


The top two movies with the highest title count frequency were extracted for each genre.


Time Taken: 3.298 seconds.

5. Tags with Most Popular Movies and Counts

This analysis associated movie titles with tags to find the most popular movies for each tag.

Tools: Hadoop MapReduce (3 mappers, 2 reducers).



Process:

The 

movies and tags datasets were joined using movieId.


The movie titles were grouped by their tags.

The most popular movies were identified by counting title occurrences for each tag, with ties resolved alphabetically.


Time Taken: 7.918 seconds.

6. Movie Counts per Genre

This analysis determined the number of movies for each genre.

Tools: Apache Pig.

Process: A Pig script was used to load movie data, split genres, group by genre, and count the number of movies in each group.

Time Taken: Approximately 7 seconds.

7. Movies with the Most Tags

This analysis identified the movies with the highest number of associated user-generated tags.

Tools: Apache Pig.

Process: A Pig script was used to join movie and tag data, group by movie ID, count tags, and then sort and limit the results to the top 10.

Time Taken: 49 seconds.

8. Top Movie Tags Based on Genome Scores

This analysis identified the most relevant tags based on movie genome scores.

Tools: Apache Pig.

Process: A Pig script was used to load genome-scores.csv and tags.csv, join them, sort by relevance, and then group and count tags to identify the most relevant ones.

Time Taken: 51 seconds.

Conclusion
The use of Hadoop MapReduce and Apache Pig allowed for efficient processing of the Movies 25M dataset, providing valuable insights into user preferences, genre popularity, and content associations. These findings can be used to improve recommendation systems and content discovery strategies for streaming services.
