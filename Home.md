Welcome to the pinspire wiki! This is a dedicated document for my design behind pinspire -- a personalized search engine that makes recommendation for image searching based on collection of images.

1. Two recommendation system
- content-based recommendation system 
- collaborative filtering
The latter leverages the user' correlation to make recommendations, however, suffers from the needs of significant amount of data, as well as the `cold start` problem, where a new item/user is introduced without previous history. The content-based recommendation system, on the other hand, converts the items in the representation space, which allows us to recommend/search for similar items in the database.

In this project, I used the first one, as it is more durable particularly for this project.

2. Build my image representation
2.1 Features that characterizes the image(s).
There are many choices of image representation for this problem, but comes with different trade-offs. One could build an end-to-end model which calculates the similarity between images given the reference image as input, which is not feasible as we need to train a model for every reference images. A second way to scale our computation down is to embed the images, which is similar to word embedding such as `word2vec`. The procedure of such methods would be: first train the images according to some `(image, label)` dataset using a neural network, which could convert the image matrix representation (for example `227x227x3`) to a much smaller vector representation `image2vec`. One could therefore calculate the similarity between different images.




