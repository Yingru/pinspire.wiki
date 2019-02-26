Welcome to the pinspire wiki! This is a dedicated document for my design behind pinspire -- a personalized search engine that makes recommendation for image searching based on collection of images.

1 Two major recommendation algorithms are:
- content-based recommendation system 
- collaborative filtering
The latter leverages the user' correlation to make recommendations, however, suffers from the needs of significant amount of data, as well as the `cold start` problem, where a new item/user is introduced without previous history. The content-based recommendation system, on the other hand, converts the items in the representation space, which allows us to recommend/search for similar items in the database.

2. Build representation for items

