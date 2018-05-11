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

_Born Wrong_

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

Whereas the bullet points above list my speculations about what they might be talking about, doing TF-IDF on post in specific periods of time (compared to the rest of the blog) should allow actual insight into what is being talked about at any given moment.

* For Trans Blog, part of the spike in June 2015 is talking about the Rachel Dolezal controversy. Dolezal resigned from her position with the NAACP on June 15, 2015. The word with the 4th highest TF-IDF score from May 15 to July 15 2015 for Trans Blog is "dolezal".
* Unrelated to political issues, A Boy and Her Dog seems to have gone to Italy around September or November 2016, based on the appearance of the words "Italy", "trip", and "Venice".
* Halloween in 2016 was when Raising My Rainbow had her son meet Bob the Drag Queen. This is made incredibly clear from the words "bob", "drag", "queen", and "halloween", all of which appear in the top 10 TF-IDF scores for the time window.
* In October 2017, Hanna McKnight is talking about trans bathroom politics ("transgender", "restroom", "right"), and possibly a specific law, based on the presence of the word "state"

The main conclusion, however, is that this method actually doesn't do a great job of picking out the most important topics from a time period. Although I have read posts about the 2016 election on multiple blogs from this list, this was not reflected in the word use in the time periods I investigated. It is possible that narrower time ranges would reveal more, but that is impractical, as you would need to be zeroing in on a specific event, in which case you may as well look at the posts directly. The fact is, people don't tend to post repeatedly about the same topic. They make a single post or maybe two and move on until there are updates, so the most commonly used words in a larger time window (meaning about 2 months) will not reflect the content of a post about a specific event.

## Word Frequency Over Time

[[Week Eleven|Week Eleven]]

<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-CFlourish-Trump.png" alt = "use of 'Trump' over time in Clare Flourish" width="60%">

The graph above and the following graphs let you look at the frequency of a single word on a blog over time (blue) compared to the overall post frequency over time (orange). Comparing to the overall post frequency distinguishes between spikes that are caused by using a specific word more often and spikes that are caused by an increase in posts about all topics. As an example, the use of the word 'Trump' on Clare Flourish's blog is shown above. As expected, the frequency of use increases significantly around the time of the election.

<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-HMcK-crossdress.png" alt = "use of 'crossdress' over time in Hannah McKnight" width="32%">
<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-TransBlog-transvestite.png" alt = "use of 'transvestite' over time in Trans Blog" width="32%">
<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-RmyR-crossdressORtransvestite.png" alt = "use of 'crossdress' or 'transvestite' over time in Raising My Rainbow" width="32%">

I looked first at words that I would describe as "outdated, but okay to use for yourself or others who have said they're comfortable with those words". In the graphs above, I looked at 'crossdress'/'crossdresser'/'crossdressing' and 'transvestite' (left to right: 'crossdress' in Hannah McKnight, 'transvestite' in Trans Blog, 'crossdress' and 'transvestite' in Raising My Rainbow). It would appear that these words are "preference words", by which I mean that some people choose to use them and some don't, but generally the preference does not change over time. Rather than moving from an "outdated" term to a "more modern" one, people tend to either identify with these words and stick with it, or choose not to use them at all. Both Hannah McKnight and Trans Blog use 'crossdress' and 'transvestite' consistently, approximately in proportion to their overall post frequency. Raising My Rainbow, on the other hand, never uses either of those words, despite the fact that her son is a cis boy whose gender expression changes day to day; there are many people who would choose to call his gender presentation "crossdressing", but Raising My Rainbow opts for words like "gender expansive" and "gender creative".

<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-RmyR-transgendered.png" alt = "use of 'transgendered' over time in Raising My Rainbow" width="49%">
<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-TransBlog-transgendered.png" alt = "use of 'transgendered' over time in Trans Blog" width="49%">

'Transgendered', on the other hand, is a word that tends to fall out of favor over time (right: Raising My Rainbow, left: Trans Blog). Raising My Rainbow and Trans Blog are two blogs that come from very different perspectives and have very different opinions. Raising My Rainbow is by the mother of a gender creative son and has pretty typical liberal views. Trans Blog is written by a trans woman who is intensely critical of mainstream trans politics and has views many would classify as being more conservative. Regardless, both blogs use the word "transgendered" early on, but it fades from use over time. Where as "crossdress" and "transvestite" are preference words, there is a decent consensus that "transgendered" is simply incorrect (as seen in this project and from my own personal experiences).

<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-genderkid-testosterone.png" alt = "use of 'testosterone' over time in genderkid" width="32%">
<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-JanitorQ-testosterone.png" alt = "use of 'testosterone' over time in janitorqueer" width="32%">
<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-HerDog-testosterone.png" alt = "use of 'testosterone' over time in A Boy and Her Dog" width="32%">

All of the blogs written by transmasculine people discuss 'testosterone' to a significant extent (left to right: genderkid, janitorqueer, A Boy and Her Dog). Both genderkid and janitorqueer use the word 'testosterone' from the beginning of the blog and pretty consistently throughout. A Boy and Her Dog begins to talk about testosterone later on as they start to consider it as part of their transition, but they also talk about it with significant frequency.

<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-BeardedGQ-estrogen.png" alt = "use of 'estrogen' over time in Bearded Genderqueer" width="49%">
<img src="https://github.com/krejci7/special-studies-2018/blob/master/WordFreq-CFlourish-estrogen.png" alt = "use of 'estrogen' over time in Clare Flourish" width="49%">

In contrast, essentially none of the transfeminine blogs discuss 'estrogen' (right: Bearded Genderqueer, left: Clare Flourish). HMcK and TransBlog don't mention the word 'estrogen' even once. This is consistent with my own observations online. Transmasculine communities focus a lot on hormones. I spend less time interacting with transfeminine communities, so I can't speak as confidently, but I see much more focus on social transition and presentation (or even surgical transition) than hormonal transition, at least in public forums.

## Cosine Similarity

[[Week Eight|Week Eight]]

<img src="https://github.com/krejci7/special-studies-2018/blob/master/heatmap.png" alt = "heatmap showing similarity between all blogs" width="50%">

The heatmap above shows similarity between different blogs (darker = higher similarity; 0 = BeardedGQ, 1 = BornWrong, 2 = CFlourish, 3 = DTando, 4 = genderkid, 5 = HerDog, 6 = HMcK, 7 = JanitorQ, 8 = RadQ, 9 = RmyR, 10 = TransBlog). Most notably, Hannah McKnight and Raising My Rainbow show very little similarity to any other blog. This isn't terribly surprising; Hannah McKnight is the only one to use the word 't-girl' (which she does frequently) and talks about crossdressing, and Raising My Rainbow is the only one who is talking about a child. It makes sense that these people would use different language since they are talking about very different topics than most other blogs.

<img src="https://github.com/krejci7/special-studies-2018/blob/master/heatmap-6and9removed.png" alt = "heatmap showing similarity between certain blogs" width="50%">

Removing Hannah McKnight and Raising My Rainbow from the comparison (darker = higher similarity; 0 = BeardedGQ, 1 = BornWrong, 2 = CFlourish, 3 = DTando, 4 = genderkid, 5 = HerDog, 6 = JanitorQ, 7 = RadQ, 8 = TransBlog) shows that Darlene Tando, LCSW also uses very different language from the other blogs. Once again, this makes logical sense. Darlene Tando is a therapist who talks mostly about trans kids. The other blogs are primarily trans people talking about trans politics or transition. Radically Queer also shows pretty significant dissimilarity from Born Wrong, A Boy and Her Dog, and janitorqueer. Beyond that, it is hard to distinguish significant similarities or differences between blogs.

## "Modern" vs. "Dated" Language

### "Modern" vs. "Dated" Over Time For Individual Blogs

[[Week Nine|Week Nine]]

<img src="https://github.com/krejci7/special-studies-2018/blob/master/tfidfOverTime-RmyR.png" alt = "'modern' vs. 'dated' word frequency over time for Raising My Rainbow" width="60%">

The graph above shows the average TF-IDF value over time for words in a "modern" word set (orange) and a "dated" word set (blue) for Raising My Rainbow. This blog uses significantly more "dated" words earlier on, and uses them less frequently over time. She moves away from using words like "homosexual", "prehomosexual", "protogay", and "transgendered" and towards words like "gay" and "transgender".

In hindsight, I wish I had split my "dated" word set into "preference words" vs. truly dated words. As discussed when looking at [Word Frequency Over Time](#word-frequency-over-time), there is a significant difference between words that some people choose to use for themselves while others don't (such as transvestite, transsexual, etc.) and words that are pretty universally determined to be incorrect (such as transgendered, transgenders, use of 'transform' or 'transformation' in place of 'transition' etc.). While preference words often correlate with certain political/social views or specific identities, they don't often change over time. On the other hand, a person who uses 'transgendered' at the beginning of their blog's existence is likely to learn the proper vocab over time and stop using the incorrect word. Additionally, a person who uses 'transsexual' and 'transgendered' is likely to be using them because they don't know the accepted vocabulary, whereas a person who uses 'transsexual' and 'transgender' is more likely to be using 'transsexual' because it is a word they prefer.

## Naive Bayes Classification

[[Week Ten|Week Ten]], [[Week Eleven|Week Eleven]], [[Week Thirteen|Week Thirteen]]

<img src="https://github.com/krejci7/special-studies-2018/blob/master/confusionmatrix-fulltestingset.png" alt = "confusion matrix showing real and predicted assignments" width="60%">

The Naive Bayes classifier was surprisingly very successful at identifying which blog wrote different posts. Using the full testing set, it was 100% successful at identifying posts from Bearded Genderqueer, Born Wrong, and Radically Queer. These are the three smallest blogs. I would have initially thought it would get those wrong more often because it had fewer posts from each one in the training set, but it seems that it actually does better (possibly because there are simply fewer opportunities to be wrong because it is being tested on a smaller set of posts). It also has very high success with Darlene Tando, A Boy and Her Dog, and genderkid.

It has the most difficulty with Hannah McKnight, which it confuses most often with genderkid, Raising My Rainbow, and Trans Blog. This is surprising to me because looking at the blogs, Hannah McKnight seems to use some of the most distinctive language. She is the only one to use the word 't-girl', and she uses it frequently, _and_ talks about crossdressing, which few of the other blogs do. Misidentifying a Hannah McKnight post as being from Raising My Rainbow is surprising as well, because Raising My Rainbow posts about her young son (and is the only one to use the words 'C.J.' (her son's name), 'gender creative', and 'gender expansive' on a regular basis). Given the distinctive word choices, I would not have expected the classifier to confuse these blogs specifically.

Trans Blog also has a somewhat lower success rate. It is most commonly confused with Darlene Tando and Born Wrong. I would expect it to be confused with Born Wrong; both of these blogs talk about being rather critical of mainstream trans politics, and people who have similar views often have blogs that use similar terms. I'm more surprised that Darlene Tando (a therapist for trans kids) would be using sufficiently similar language to confuse the classifier.

For an example of the classifier being wrong in a very different pattern, Raising My Rainbow has an 81% success rate, and the incorrect assignments are pretty evenly divided between all of the other blogs. There aren't any individual blogs that the classifier seems to believe are most similar to Raising My Rainbow.