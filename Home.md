## Introduction

Facing a lack of acceptance or a need to stay closeted in their in-person interactions, transgender people often turn to the internet for support and social connections. Partially as a result of this, there exist a wide variety of blogs written by or about trans people. This project uses the python Natural Language Toolkit (nltk) to analyze the language used in eleven different blogs made by or about trans individuals. Many of them use these blogs as a platform to talk about their lives, political opinions, and social or physical transitions. The blogs were selected to represent a variety of perspectives, although it certainly does not claim to be a comprehensive list. By comparing blogs written by people of different ages, genders, cisgender/transgender status, and political leanings, I will look at how these different perspectives correspond with language use, and how the use of language in these settings evolves over time.

### Blogs Used - Descriptions and Abbreviated Titles

The Bearded Genderqueer (BeardedGQ) - a nonbinary transfeminine person talking about gender and their daily life - https://beardedgenderqueer.wordpress.com/home/blog/

Born Wrong - a detransitioned butch lesbian talking mostly her opinions on various topics in trans discourse - https://b0rnwr0ng.wordpress.com/

Clare Flourish (CFlourish) - a trans woman who talks about her opinions on various trans-related topics as well as her own life - https://clareflourish.wordpress.com/category/trans/

Darlene Tando, LCSW (DTando) - a cis therapist for trans clients - https://darlenetandogenderblog.com/

genderkid - "thoughts on gender by a queer Argentinian trans boy"; talks mostly about his personal life and his transition - https://genderkid.wordpress.com/

A Boy and Her Dog (HerDog) - "on the border of trans and butch"; talks mostly about their personal life - https://aboyandherdog.com/

Hannah McKnight (HMcK) - a t-girl / trans woman who talks about crossdressing and her personal life - https://hannahmcknight.org/

janitorqueer (JanitorQ) - a genderqueer janitor who focuses primarily on life updates with some talk of their transition - https://janitorqueer.com/

Radically Queer (RadQ) - a queer feminist activist; zie writes about politics and trans issues - https://radicallyqueer.wordpress.com/category/gender/trans/

Raising My Rainbow (RmyR) - the cis mother of a gender creative son; discusses life updates that pertain to her son - https://raisingmyrainbow.com/

Trans Blog - a trans woman who is critical of mainstream trans politics - https://transblog.grieve-smith.com

## Results

[[Results Overview|Results]]

Week One: [[scraping|Week One]]

Week Two: [[stemming, POS tagging|Week Two]]

Week Three: [[chunking, NER, lemmatizing, intro to TF-IDF|Week Three]]

Week Four: [[wup_similarity|Week Four]]

Week Five: [[TF-IDF with scikit-learn, simple post frequency over time|Week Five]]

Week Six: [[post frequency over time, tfidf3.py|Week Six]]

Week Seven: SPRING BREAK

Week Eight: [[TF-IDF across all blogs, dated vs. modern TF-IDF, cosine similarity|Week Eight]]

Week Nine: [[modern vs. dated over time|Week Nine]]

Week Ten: [[Naive Bayes, TF-IDF buckets (rough)|Week Ten]]

Week Eleven: [[fix TF-IDF buckets, word freq over time, modern vs. dated all blogs over time, confusion matrix|Week Eleven]]

Week Twelve: [[TF-IDF buckets with range slider|Week Twelve]]

Week Thirteen: [[all blogs post freq stack plot|Week Thirteen]]

## Conclusion

This project did not result in any overarching conclusions about language used in trans blogs, but it provided a lot of information about the utility of the methods used. While graphs about the post frequency for different blogs (or all blogs combined) were very successful, they say little about the blogs' content. Doing TF-IDF on certain time periods to try to see what the blogs were talking about is difficult; it takes a very narrow time range to return useful results, at which point it is easier to go read the blog directly. The Naive Bayes classifier does a very good job of distinguishing between the different blogs, which suggests that there are clear differences in the language they use that the other methods used in this project may not have picked up on.