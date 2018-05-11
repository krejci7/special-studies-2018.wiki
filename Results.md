**On This Page**

[Post Frequency Over Time](#post-frequency-over-time)

[TF-IDF Buckets](#tf-idf-buckets)

[Word Frequency Over Time](#word-frequency-over-time)

[Cosine Similarity](#cosine-similarity)

["Modern" vs. "Dated" Language](#modern-vs-dated-language)

[Naive Bayes Classification](#naive-bayes-classification)

## Post Frequency Over Time

### Post Frequency Over Time For Individual Blogs

[[Week Five|Week Five]], [[Week Six|Week Six]]

The most common trend observed is simply that most blogs have a significantly higher post frequency when the blog is first created, and the post frequency decreases over time, with some spikes of activity throughout. Blogs that show different behavior, additional trends, or anomalies are detailed below.

<img src="https://github.com/krejci7/special-studies-2018/blob/master/PostFreqBornWrong.png" alt = "post frequency over time for Born Wrong" width="60%">

Born Wrong is a very small blog (32 posts at the time of analysis), which creates certain artifacts in the post frequency graph. First, it is impossible to get a smooth curve because the number of posts is so small. Second, the diagonal line from March 2017 to June 2017 represents a period of time in which no posts were made, which is not seen in most other blogs.

_Clare Flourish_

<img src="https://github.com/krejci7/special-studies-2018/blob/master/PostFreqCFlourish.png" alt = "post frequency over time for Clare Flourish" width="60%">

Clare Flourish is an example that goes directly against the original trend described, with no apparent reason. Whereas most blogs begin with a higher post frequency and decrease over time, Clare's post frequency increased significantly mid-2015 and has been sustained since then.

_Trans Blog_

<img src="https://github.com/krejci7/special-studies-2018/blob/master/PostFreqTransBlog.png" alt = "post frequency over time for Trans Blog" width="60%">

Trans Blog spans an impressive period of time (about 10 years) with a two year hiatus and an impressive comeback, which is unusual. Generally (from my own observations), once a blog is inactive, it's more or less done forever.

### Post Frequency Over Time For All Blogs

[[Week Thirteen|Week Thirteen]]

<img src="https://github.com/krejci7/special-studies-2018/blob/master/PostFreqAllBlogs.png" alt = "post frequency over time for all blogs side by side" width="85%">

* Trans Blog boasts the longest lifespan, as it began in 2006 (earlier than any other blog used in this project) and continued posting until very recently.
* Born Wrong and Radically Queer have a very similar number of total posts (26 and 32, respectively), but Radically Queer has these posts spread out slowly over about 9 years, whereas BornWrong was only active for about 2 years. It is worth noting that for this project, only posts tagged as "trans" on Radically Queer were used; the blog as a whole produced more than 32 posts in 9 years.
* Looking at the graphs, it can be predicted that Clare Flourish might have the largest total number of posts, as the blog has existed for a number of years and consistently has a high post frequency (and the number of posts confirms this hypothesis: 560 total, compared to 330 for Raising My Rainbow, the second largest blog)

A stacked plot of post frequencies is available [here](https://plot.ly/~jkrejci/122). Multiple blogs show coinciding spikes around the following times (accompanied by current events that may have increased posting, when applicable):
* September 2013
* March 2014
* June 2015 - Supreme Court Rules for Same-Sex Marriage (June 26 2015)
* September 2016 - the upcoming Clinton vs. Trump election (November 2016)
* October 2017

## TF-IDF Buckets

[[Week Ten|Week Ten]], [[Week Eleven|Week Eleven]], [[Week Twelve|Week Twelve]]

Whereas the bullet points above list my speculations about what they might be talking about, doing TF-IDF on post in specific periods of time (compared to the rest of the blog) allows actual insight into what is being talked about at any given moment.

* For Trans Blog, part of the spike in June 2015 is talking about the Rachel Dolezal controversy. Dolezal resigned from her position with the NAACP on June 15, 2015. The word with the 4th highest TF-IDF score from May 15 to July 15 2015 for Trans Blog is "dolezal".
* Unrelated to political issues, A Boy and Her Dog seems to have gone to Italy around September or November 2016, based on the appearance of the words "Italy", "trip", and "Venice".
* Halloween in 2016 was when Raising My Rainbow had her son meet Bob the Drag Queen. This is made incredibly clear from the words "bob", "drag", "queen", and "halloween", all of which appear in the top 10 TF-IDF scores for the time window.
* In October 2017, Hanna McKnight is talking about trans bathroom politics ("transgender", "restroom", "right"), and possibly a specific law, based on the presence of the word "state"


The main conclusion, however, is that this method actually doesn't do a great job of picking out the most important topics from a time period. Although I have read posts about the 2016 election on multiple blogs from this list, this was not reflected in the word use in the time periods I investigated. It is possible that narrower time ranges would reveal more, but that is impractical, as you would need to be zeroing in on a specific event, in which case you may as well look at the posts directly. The fact is, people don't tend to post repeatedly about the same topic. They make a single post or maybe two and move on until there are updates, so the most commonly used words in a larger time window (meaning about 2 months) will not reflect the content of a post about a specific event.

## Word Frequency Over Time

[[Week Eleven|Week Eleven]]

## Cosine Similarity

[[Week Eight|Week Eight]]

### "Modern" vs. "Dated" Cosine Similarity

[[Week Eight|Week Eight]]

## "Modern" vs. "Dated" Language

### "Modern" vs. "Dated" Over Time For Individual Blogs

[[Week Nine|Week Nine]]

_The Bearded Genderqueer_

_Born Wrong_

_Clare Flourish_

_Darlene Tando, LCSW_

_genderkid_

_A Boy and Her Dog_

_Hannah McKnight_

_janitorqueer_

_Radically Queer_

_Raising My Rainbow_

_Trans Blog_

### "Modern" vs. "Dated" Over Time For All Blogs

[[Week Eleven|Week Eleven]]

## Naive Bayes Classification

[[Week Ten|Week Ten]], [[Week Eleven|Week Eleven]], [[Week Thirteen|Week Thirteen]]