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