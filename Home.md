### Introduction

Facing a lack of acceptance or a need to stay closeted in their in-person interactions, transgender people often turn to the internet for support and social connections. Partially as a result of this, there exist a wide variety of blogs written by or about trans people. This project uses the python Natural Language Toolkit (nltk) to analyze the language used in eleven different blogs made by or about trans individuals. Many of them use these blogs as a platform to talk about their lives, political opinions, and social or physical transitions. The blogs were selected to represent a variety of perspectives, although it certainly does not claim to be a comprehensive list. By comparing blogs written by people of different ages, genders, cisgender/transgender status, and political leanings, I will look at how these different perspectives correspond with language use, and how the use of language in these settings evolves over time.

### Blogs Used and Abbreviated Titles

The Bearded Genderqueer (BeardedGQ) - https://beardedgenderqueer.wordpress.com/home/blog/

Born Wrong - https://b0rnwr0ng.wordpress.com/

Clare Flourish (CFlourish) - https://clareflourish.wordpress.com/category/trans/

Darlene Tando, LCSW (DTando) - https://darlenetandogenderblog.com/

genderkid - https://genderkid.wordpress.com/

A Boy and Her Dog (HerDog) - https://aboyandherdog.com/

Hannah McKnight (HMcK) - https://hannahmcknight.org/

janitorqueer (JanitorQ) - https://janitorqueer.com/

Radically Queer (RadQ) - https://radicallyqueer.wordpress.com/category/gender/trans/

Raising My Rainbow (RmyR) - https://raisingmyrainbow.com/

Trans Blog - https://transblog.grieve-smith.com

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

..

Future work:
* ~~similarity between blogs, rather than just between posts~~
* ~~NaiveBayes classification to predict which blog wrote a post~~
* ~~analysis of use of dated or modern terms over time for each blog (e.g. transsexual, sex change, "born a man" vs. transgender, SRS, "assigned male")~~
* ~~analysis of use of dated or modern terms between blogs; assess whether or not the language is what you expect of the individual writing the blog (e.g. the mom of the 10 year old "gender creative" child is cis but still probably uses modern language whereas a 60 year old trans woman may use more outdated language)~~
* ~~heat map color scheme is not intuitive to me~~
* ~~fix TF-IDF buckets (compare bucket to whole blog)~~
* ~~post frequency over time provides a graph that isn't terribly visually appealing~~
* ~~TF-IDF on different buckets instead of just looking with your eyes (look at top 5 works that describe the peak)~~
* ~~overlay posts over time for specific words (be able to input any word you want)~~
* ~~"confusion matrix"~~
* ~~remove HerDog and RmyR from cosine similarity and see if you can get finer resolution~~
* assemble specifically modern words and remove general terms like "trans" from modern vs. dated TF-IDF
* ~~modern vs. dated over time for all blogs~~
* stacked plot for modern vs. dated over time for all blogs
* ~~stacked plot for FreqOverTime-AllBlogs.py~~
* ~~write introduction~~
* assemble results
* write conclusion
