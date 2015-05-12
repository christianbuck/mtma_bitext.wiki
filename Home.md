# Welcome to the mtma_bitext wiki!

# Linguee Recall Study

I selected 68 French words that occur 10 times in news2014.fr (I could select many more), and crawled them with Linguee. This gave me 736 URL pairs, along with aligned sentence fragments. The goal of the study is to find out how many of these we crawl with our baseline pipeline, so we have a sense of where we lose the most, and hence we could get the largest gain by better methods.

## PDF files

230 of the 736 URLs point to pdf files. These are not in CommonCrawl.

* Total number of URLs: 736 (508 unique)
* Loss: 31%
* Remaining: 506 (367 unique)

## Do we have the URLs?

Are the URLs currently still alive?
Do they exist in CommonCrawl?

(still crunching the numbers)

## Do we select the web domain related to the URL in the baseline pipeline?

The baseline pipeline here is URL matching.

* Starting point: 506 URLs (367 unique)
* Loss: 64%
* Remaining: 179 URLs (50 unique)

## Do we have the actual URLs in the web domain set?

* Starting point: 179 URLs (50 unique)
* Loss: almost 100%
* Remaining: a handful

There is something severely flawed here... Either CommonCrawl really does have hardly any of the URLs or the indices are buggy. I am waiting for Christian to figure this out.

## Do we extract the sentence pair?

For now, the starting point are the URLs from Linguee, for which we successfully downloaded HTML documents (file download word, French contains the matched word).

* Starting point: 193 URL pairs
* Loss:
* Remaining:
