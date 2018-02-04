**Week One (so far)**

Scraped content from six blogs. Currently, each post is saved in a text file. Changing to a dictionary would likely be ideal, but scraping presented more of a challenge than expected.

Both _Raising My Rainbow_, _Clare Flourish_, and _janitorqueer_ did not provide full post content in the RSS feed. Requests.get() was used to get content from the link to the full post.

`url = e.link`<br>
`req = requests.get(url)`

Beautiful Soup was used to pull out the entry content, and .split() was used to remove unnecessary content from the end of the posts (e.g. share buttons, advertisements).

Amanda Jette Knox, the only blog hosted on Squarespace, created an extra problem. The different pages are specified with long numbers like ?offset=1490242109714, so links for pages 2, 3, and so on can't be easily predicted. At this point, this blog hasn't been scraped, and I'm not sure how I would proceed with this one.