# Movie_Rec_Model-Collaborative_Filtering
This repository contains a Movie Recommendation System built using Collaborative Filtering with KNN (K-nearest neighbours) algorithm and cosine similarity.  The system recommends based on users’ preferences and past behaviors by finding movies similar to those they’ve rated using patterns from all users.

As new content is continuously generated at an exponential rate, it becomes inefficient to analyze the entire dataset of users or items when making recommendations. To improve the speed of generating recommendations, we focus on collaborative filtering approach involving KNN(K-nearest neighbours) principle and cosine angle as a parameter to find the similarity between the users.

<img width="998" height="531" alt="ContentVsCollaborative" src="https://github.com/user-attachments/assets/3a983ea3-a605-4bef-8514-e4aa849a1060" />

Item-based collaborative filtering is a recommendation algorithm that suggests items to users based on the similarity between items, rather than users. By analyzing user-item interaction data, it identifies items similar to those a user has previously liked or purchased. It is often more stable and scalable than user-based approaches because item similarities are more constant over time. 

## Dataset
The dataset used in this model is MovieLens (ml-latest-small) that describes 5-star rating and free-text tagging activity from MovieLens, a movie recommendation service. It contains 100836 ratings and 3683 tag applications across 9742 movies. These data were created by 610 users between March 29, 1996 and September 24, 2018. This dataset was generated on September 26, 2018. Users were selected at random for inclusion. All selected users had rated at least 20 movies. No demographic information is included. Each user is represented by an id, and no other information is provided.

## Frontend
The system uses **Gradio** for a simple and interactive frontend. Users can input a movie name and get top N recommended movies instantly with their cosine distances.  
Here is the Screenshot of local domain interface:

<img width="1918" height="902" alt="Screenshot 2026-02-12 110009" src="https://github.com/user-attachments/assets/44c7f344-eca1-4504-8d71-23b576e0c1e4" />
