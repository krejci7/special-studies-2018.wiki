This week I tried to make a frequency over time plot in which you could calculate the top five words in a time ranger interactively using a range slider. It went terribly!

Attempt One:

Upon learning that Plotly zoom events didn't work in Python, I decided to go for the challenge of coding it in Javascript. Turns out this may or may not be possible, and certainly isn't possible at my ability level. Using codepen.io, I couldn't load my own data file because it came from a different server than where it was being run. Running the files locally, I was able to load my data file, but I couldn't load the Plotly src because it came from a different server than where it was being run. After a good amount of effort, I abandoned this.

Attempt Two:

Plotly widgets in Jupyter have certain events available, including an on_zoom event. I put quite a bit of effort into getting this to work, but it continuously returns the x range as being [None, None]. My final conclusion is that I'm pretty sure it's because the x axis is a series of dates, and it seems like maybe the on_zoom event can't handle dates. Maybe there's a way around this, but I was unable to find it.