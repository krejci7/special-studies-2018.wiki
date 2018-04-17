**Week One**

Scraped content from eleven blogs. Currently, each post is saved in a text file. Changing to a dictionary would likely be ideal, but scraping presented more of a challenge than expected.

_Raising My Rainbow_, _Clare Flourish_, and _janitorqueer_ did not provide full post content in the RSS feed. Requests.get() was used to get content from the link to the full post.

`url = e.link`<br>
`req = requests.get(url)`

Beautiful Soup was used to pull out the entry content, and .split() was used to remove unnecessary content from the end of the posts (e.g. share buttons, advertisements).

_Amanda Jette Knox_, the only blog hosted on Squarespace, created an extra problem. The different pages are specified with long numbers like ?offset=1490242109714, so links for pages 2, 3, and so on can't be easily predicted. At this point, this blog hasn't been scraped, and I'm not sure how I would proceed with this one.

_janitorqueer_ created quite an issue too, as its post content was not labeled with a consistent id, making it very difficult to separate the content from the comments below it. Ultimately, I had to clear the divs containing comments before extracting the page content.

`tag = soup.find(id="comments")`<br>
`tag.clear()`

**Week Two**

Created a processing file that can do one of three things:
1. stem the contents of a file
2. tag the parts of speech of the contents of a file
3. stem the contents of a file, and then tag the parts of speech of the stemmed content

The file (processing.py) asks the user to input the blog title (or rather, the abbreviation of the blog title that I use to name the folders) and the number of posts to be processed, so it can be used to analyze any blog. If wanted, the stemmed content can be outputted into a series of text files in the ProcessedPosts folder.

Currently, the ProcessedPosts folder is empty because I'm not sure how I'm going to want my files processed. Stemming the content often affects how the parts of speech are tagged, so I left open the option of doing one or both of those types of processing. Given how processing.py is set up and how easy it is to modify, processing will be very easy once I've decided what type of output is most desirable moving forward.

**Week Three**

Fixed the outputs for all the raw posts and processed posts. Previously, I'd been dumping the content into a text file. Now they are stored in text files as dicts, which have proven to be much easier to handle. The ProcessedPosts folder now contains the dicts from the RawPosts with "stemmed" and "pos" fields appended (stemmed post content and contented tagged with the parts of speech, respectively).

Fiddled around with chunking, NER, and lemmatizing. Made two files (ChunkingPractice.py and LemmatizingPractice.py) which both use the most recent post of BeardedGenderqueer to experiment with the new concepts.

I started experimenting with how I might calculate TF-IDF. tfidf.py starts with a simple example comparing two sentences, one of which clearly uses the word "dog" more frequently than the other. I chose such an obvious example in the hopes that my numbers would show what I expected, and I'd be able to easily verify whether or not the results seemed reasonable. I lemmatized the sentences first to normalize differences like "dog" vs. "dogs" and "is" vs. "are". I calculated a term frequency that was scaled by the length of the sentences (# of occurrences of each term / # of words in the sentence). I doubt it makes much of a difference in this example, but I know that the blogs I'm looking at are all vastly different lengths, so I don't want term frequencies skewed towards the larger blogs. I did the same for document frequency (# of occurrences of each term / # of words in both sentences combined). Dividing term frequency by document frequency correctly shows that "dog" is much more common in sentence 2 (TF-IDF for "dog" in sentence 2 is 2.0, whereas it's only 0.43 for sentence 1).

**Week Four**

Fiddled around with the tools discussed in the wordnet tutorial. Experimented with making a (very simple) program that would check word similarity to identify plagiarized content. Currently, it checks word-for-word for similarity. Essentially, it'll catch content that has been directly copied and pasted with some words swapped out with synonyms, but if you add in an extra word (or even a punctuation mark) it throws off the whole comparison and tricks the system. Clearly not an effective way to check for plagiarism in the real world, but it worked as a simple way to explore wup_similarity and other wordnet tools.

**Week Five**

Went through the NLP modules for the week. I plan to use the naive bayes algorithm to crudely classify blog posts as more or less positive/negative. I can use those numbers to compare between blogs and/or over time.

This week, I focused on two things: TF-IDF and post frequency over time. I had implemented a calculation of TF-IDF by hand in week three. This time, I used scikit-learn's TfidfVectorizer. Although the code is sloppy, it does effectively calculate TF-IDF for each word in each sentence. Modifications will be needed before it can be applied to a large quantity of posts. First, the code is sloppily written; much of what is coded manually to repeat for each sentence will need to be put in a for loop to iterate through each post. Second, although looking at every single word is reasonable when comparing two short sentences, it would be overwhelming to look at every single word used in 300 posts on a full blog. The code will need to be modified to only take into consideration a certain number of most common words. Third, something needs to be done with these numbers. It's swell to have values for TF-IDF, but they are not that much fun to look at unless they're put in a context that gives them meaning. Ideally, I'm interested in comparing similarity between word use in blogs.

I also calculated post frequency over time for each blog. This was more of a challenge than expected, but quite satisfying. First, the timestamps extracted from each post needed to be formatted more conveniently. The scrapers were modified to save the raw timestamp as well as the "dateobj", in which the date was saved as YYYY-MM-DD. FreqOverTimeSimple.py easily extracts a date (datetime.date) from the "dateobj" string. The program plots the number of posts in each month for the specified blog. You can compare any number of blogs and can choose between plotting them all on one graph or side by side. We had talked previously about calculating post frequency in overlapping time windows but I wasn't entirely sure how to implement that, so I went with the much simpler "# of posts per month". The code should be very easy to modify to calculate post frequency in more interesting ways. It should also be relatively reusable later if I want to plot other data to compare between blogs. This was a fun challenge given that I had no idea how to plot in Python (nor did I know how to use datetime).

**Week Six**

This week, I improved my post frequency over time calculations. The program now uses a sliding window with an adjustable size, rather than just calculating posts per month. It also no longer requires that you enter the number of posts you'd like to analyze for the blog.

The file tfidf3.py provides a class which takes a set of documents and calculates tf-idf for the set. It can provide the n most common words in a specific document, the n most common words in the entire set, the cosine similarity between two documents, or the cosine similarity array for the entire set. tfidf3.py also provides a function (process) which takes a list of documents and lemmatizes them, returning a list of processed documents.

tfidfBeardedGQ.py calculates cosine similarity between different posts in the blog Bearded Genderqueer. This could easily be modified to work for any blog.

**Week Seven**

Spring break!

**Week Eight**

Dumped the entire contents of each blog into separate text files (one file per blog). Calculated TF-IDF across entire blogs and cosine similarity between different blogs. For now, the results are presented as a heatmap. Worthwhile conclusions include,
* HerDog and RmyR are noticeably dissimilar to all other blogs (including each other)

Created a list of "dated" vs. "modern" terms to look at and calculated cosine similarity between blogs, considering only those terms. The results were largely unsurprising. Worthwhile conclusions include,
* expected: the gendercritical detransitioned woman (BornWrong) only showed significant similarity to the gendercritical transfem (TransBlog)
* unexpected: TransBlog, despite having some very controversial opinions, shows high similarity to almost every blog
* expected: the cis middle aged female therapist (DTando) uses language most similar to the cis middle aged mother of a trans child (RmyR) and vice versa
* ?: "T-girl" HMcK has minimal similarity to any other blog
* unexpected: the most radical/liberal blog (RadQ) shows very little similarity to DTando and RmyR even though those two use modern language; this makes sense in hindsight because RadQ is highly political and radical whereas DTando and RmyR are more moderately liberal and are child-focused
* unexpected: middle aged trans woman with sometimes dated language (CFlourish) not only landed in the more modern group, but managed significant similarity to RadQ
* expected: middle aged "border of trans and butch" (HerDog) manages high or moderate similarity to all other blogs; uses modern language but an unusual perspective (modern trans activism doesn't make much room for people existing on the border of two "conflicting" identities)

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