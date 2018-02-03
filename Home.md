**Week One (so far)**

Scraped content from three blogs. Currently, each post is saved in a text file. Changing to a dictionary would likely be ideal, but scraping presented more of a challenge than expected.

Both _Raising My Rainbow_ and _Clare Flourish_ did not provide full post content in the RSS feed. Requests.get() was used to get content from the link to the full post.

`url = e.link`<br>
`req = requests.get(url)`

Beautiful Soup was used to pull out the entry content, and .split() was used to remove unnecessary content from the end of the posts (e.g. share buttons, advertisements).