I trained a Naive Bayes classifier using the posts from different blogs classified by the blog name. Using the classifier to identify which blog a random post was from succeeded with about 70-80% accuracy. Promising! Looking at the 15 most informative words showed some trends that made a lot of sense. For example, the word "detransitioned" was used frequently by BornWrong, a detransitioned woman (no surprises there). "Butch" was used frequently by HerDog, who describes themself as being on the line between butch and trans (no surprises there either). "Fuck" was rarely, if ever, used by RmyR, a mother writing a blog about her son who's in elementary school (definitely no surprises there).

The bad news: Testing using small sets of posts (22 posts) from one blog at a time showed some strong biases. The results were as follows:

BeardedGQ:  0.0
BornWrong:  9.090909090909092
CFlourish:  100.0
DTando:  31.818181818181817
genderkid:  56.52173913043478
HerDog:  95.45454545454545
HMcK:  90.9090909090909
JanitorQ:  81.81818181818183
RadQ:  4.545454545454546
RmyR:  95.45454545454545
TransBlog:  77.27272727272727

Clearly, it's fantastic at identifying CFlourish. It's quite good with HerDog, HMcK, JanitorQ, RmyR, and TransBlog as well. Then things go a bit downhill. It is successful 9% of the time with BornWrong (with 11 blogs, guessing randomly should give you about a 9% success rate), and it only guesses right 4.5% of the time with RmyR, which is worse than just randomly guessing. It's never successful with BeardedGQ! Not even once! That's awful!

That being said, some of those results aren't terribly surprising. BornWrong only has 26 posts. The training set probably had very few posts from the blog in it (in fact, we only even know that it had any posts at all from BornWrong because it had words listed in the most informative words). RadQ is similarly small, with only 32 posts. BeardedGQ and DTando each have about 50 posts, which makes the discrepancy between them worth looking at, but they are still smaller than any of the more successfully categorized posts.

Conclusions? This is surprisingly successful! Of course it isn't able to successfully identify posts from blogs that only have a few posts in the training set (the training set it 990 posts, half of the total number; if the documents were perfectly distributed between the training and testing sets, BornWrong would only have 13 posts to train against, which pales in comparison to CFlourish, who would have 280). I'd be curious to see how the accuracy changes with a larger testing set, but my computer is too slow for it to be worthwhile, and quite honestly I'm not sure if I'm curious enough to go in to use a lab computer to run it. I'm not sure the results will be that interesting; most likely the conclusion will remain the same: it works really surprisingly well for blogs that actually have enough posts to train it effectively.

Lacking an even remotely straightforward way to do TF-IDF on certain time buckets within the already existing FreqOverTime.py file, I set up a new file that just lets you type in a date range you're interested in for a specific blog and find its top 5 most common words in that range. Sadly, the results have been terribly uneventful. You can tell it works because checking the 10ish days around Halloween 2017 on Raising My Rainbow shows her talking all about Halloween and CJ's costume. However, that was the most interesting thing I could find. A careful zoom in around election day on a blog that I know talked about the election still only shows that they talked a lot about shoes, because their short election post is overshadowed by their much longer "An Open Letter to Shoe Designers from Transfeminine People". An even more precise zoom gives words like "fight" and "hope", but even so these aren't exactly the words that would tell you what's actually going on. The things they're talking about most are pretty consistently the same; each blog talks about being trans and what is going on in their lives. The most frequent words continue to be "trans", "genderqueer", etc. even when there are relevant current events being talked about too. What would be more interesting would be to be able to pick out new words (i.e. words that may not be terribly frequent, but are more common in this range than anywhere else).