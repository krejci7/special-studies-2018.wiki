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