Created a processing file that can do one of three things:
1. stem the contents of a file
2. tag the parts of speech of the contents of a file
3. stem the contents of a file, and then tag the parts of speech of the stemmed content

The file (processing.py) asks the user to input the blog title (or rather, the abbreviation of the blog title that I use to name the folders) and the number of posts to be processed, so it can be used to analyze any blog. If wanted, the stemmed content can be outputted into a series of text files in the ProcessedPosts folder.

Currently, the ProcessedPosts folder is empty because I'm not sure how I'm going to want my files processed. Stemming the content often affects how the parts of speech are tagged, so I left open the option of doing one or both of those types of processing. Given how processing.py is set up and how easy it is to modify, processing will be very easy once I've decided what type of output is most desirable moving forward.