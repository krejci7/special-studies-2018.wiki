**Week One (so far)**

Scraped content from nine blogs. Currently, each post is saved in a text file. Changing to a dictionary would likely be ideal, but scraping presented more of a challenge than expected.

Both _Raising My Rainbow_, _Clare Flourish_, and _janitorqueer_ did not provide full post content in the RSS feed. Requests.get() was used to get content from the link to the full post.

`url = e.link`<br>
`req = requests.get(url)`

Beautiful Soup was used to pull out the entry content, and .split() was used to remove unnecessary content from the end of the posts (e.g. share buttons, advertisements).

_Amanda Jette Knox_, the only blog hosted on Squarespace, created an extra problem. The different pages are specified with long numbers like ?offset=1490242109714, so links for pages 2, 3, and so on can't be easily predicted. At this point, this blog hasn't been scraped, and I'm not sure how I would proceed with this one.

_janitorqueer_ created quite an issue too, as its post content was not labeled with a consistent id, making it very difficult to separate the content from the comments below it. Ultimately, I had to clear the divs containing comments before extracting the page content.

`tag = soup.find(id="comments")`<br>
`tag.clear()`