Week One:
Week Two:
Week Three:
Week Four:
Week Five:
Week Six:
Week Seven: SPRING BREAK
Week Eight:
Week Nine:
Week Ten:
Week Eleven:



**Week Eight**



**Week Nine**

I updated the color scheme for the All Blogs TF-IDF cosine similarity heatmap, but I still don't know how I feel about it. I kind of like it, but it still doesn't feel like a super intuitive way to look at info. Anyway, looking at dated vs. modern terms only, it turns out the similarity seems to have way more to do with the specific identities of the people involved (e.g. binary trans vs. nonbinary/genderqueer vs. "gender creative"/gay) than their use of dated/modern language. The specific vocab list given just narrows the similarity down to trans-related words.

I can now plot average TF-IDF of modern words vs. average TF-IDF of dated words over time (specifically, TF-IDF per word per post, aka a number between 0 and 1). The general consensus seems to be that nobody really changes. Except RmyR, who really stops using so many dated terms (most likely because she stopped calling her son a "prehomosexual" or "protogay"). It can also print out the specific dated terms along with the post in which they appear, so you can manually check context if you're curious. For example, BeardedGQ only uses three terms in the dated list in the whole blog and when you check the context, all of them are used in the context of "this word is bad to say". 

**Week Ten**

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

**Week Eleven**

I fixed the TF-IDF on certain time buckets so it properly compares a certain window to the rest of the blog. The results still aren't terribly interesting. Other than RmyR, who sometimes seems to post more at the beginning of a school year, people seem to just post when they have more time or more inspiration, not when they have a specific thing they want to talk about repeatedly.

Future work:
* post frequency over time provides a graph that isn't terribly visually appealing
* ~~similarity between blogs, rather than just between posts~~
* ~~NaiveBayes classification to predict which blog wrote a post~~
* ~~analysis of use of dated or modern terms over time for each blog (e.g. transsexual, sex change, "born a man" vs. transgender, SRS, "assigned male")~~
* ~~analysis of use of dated or modern terms between blogs; assess whether or not the language is what you expect of the individual writing the blog (e.g. the mom of the 10 year old "gender creative" child is cis but still probably uses modern language whereas a 60 year old trans woman may use more outdated language)~~
* ~~heat map color scheme is not intuitive to me~~
* TF-IDF on different buckets instead of just looking with your eyes (look at top 5 works that describe the peak)
* overlay posts over time for specific words (be able to input any word you want)
* "confusion matrix"
* remove HerDog and RmyR from cosine similarity and see if you can get finer resolution
* ~~fix TF-IDF buckets (compare bucket to whole blog)~~
* assemble specifically modern words and remove general terms like "trans" from modern vs. dated TF-IDF
* start to assemble results
* modern vs. dated over time for all blogs

Questions:
* ~~can I look at TF-IDF for a specific set of words that I care about?~~
* ~~top 5 most common words from vocab list over time? or top 5 most common words overall? or top 5 that I deem relevant?~~