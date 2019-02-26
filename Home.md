Welcome to the pinspire wiki! This is a dedicated document for my design behind pinspire -- a personalized search engine that makes recommendation for image searching based on collection of images.

1. Two recommendation system
    - content-based 
    - collaborative filtering

    The latter leverages the user' correlation to make recommendations, however, suffers from the needs of significant amount of data, as well as the `cold start` problem, where a new item/user is introduced without previous history. The content-based recommendation system, on the other hand, converts the items in the representation space, which allows us to recommend/search for similar items in the database.

    In this project, I used the first one, as it is more durable particularly for this project.

2. Build my image representation

    2.1 Before **featurize** the images

    There are many choices of image representation for this problem, but comes with different trade-offs. One could build an end-to-end model which calculates the similarity between images given the reference image as input. But this method is not feasible as we need to train a model for every reference image. A second way to scale our computation down is to embed the images, which is similar to word embedding such as `word2vec`. The procedure of such methods would be: first train the images according to some `(image, label)` dataset using a neural network, which could convert the image matrix representation (for example `227x227x3`) to a much smaller vector representation `image2vec`. One could therefore calculate the similarity between different images or find closer vectors that represents similar images

    The second method is a well-established framework and could potentially be applied even at a larger scale. I ended up using a third method, which could be viewed as a even simplified version of second method, that is instead of represent the images with vectors, I represent the images based on hard coded features.

    Such simplification is adapted because:

    - To build a productive product -- pinspire in a short time, I have to limit the training and computation.
    - This framework can be cooperated with Pinterest vanilla image search algorithm, which gives a quite good results in terms of querying with text 
    - Provides some human expertise for characterizing the images. I focus on categories such as home decoration, fashion, art work, which allows me to scale down the problem even more.

    2.2 Features that characterize the images 

    I used five features (four related to the images, and one related to the text description of the images) to represent the images. Those are: content, texture, art style, color, and title/description. To characterize different features, I trained different classifiers on external datasets, and applied each of them on the images to extract the related information. 

    The external dataset that are used for training the classifiers are: 
    - [clothing pattern dataset](https://github.com/lstearns86/clothing-pattern-dataset), which contains images of clothing pattern across six different classes: `solid, striped, dotted, checkered, zigzag, and floral`.
    - [wiki art dataset](http://www.cs-chan.com/source/ICIP2017/wikiart.zip), which contains over 60,000 images of art work labeled with art style across 25 different art styles.

3. Model selection 

    The content classifier utilizes a pre-trained ResNet50, which is trained on `imagenet` and is able to detect over 1000 different objects. To train the clothing pattern and art style, a transfer learning is used, which could greatly speed up our training process. 

    For the color classification, an unsupervised K-mean clustering model is used. The predominate colors are then matched to the common color labels based on `html4` color codes. 

    For analyzing the titles and description associated with the images, I used a Naive Bayes analysis to counting the frequency of key words (after some basic words cleaning process).  More dedicated approaches can be applied here to achieve better performance (for example, a `word2vec` embedding and correlate to similar words).

