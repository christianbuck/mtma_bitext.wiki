# Welcome to the mtma_bitext wiki!

# Linguee Recall Study

I selected 68 French words that occur 10 times in news2014.fr (I could select many more), and crawled them with Linguee. This gave me 736 URL pairs, along with aligned sentence fragments. The goal of the study is to find out how many of these we crawl with our baseline pipeline, so we have a sense of where we lose the most, and hence we could get the largest gain by better methods.

## PDF files

245 of the 736 URLs point to pdf files. These are not in CommonCrawl.

* Total number of URLs: 736 (646 unique)
* Loss: 33%
* Remaining: 491 (459 unique)

## Do we have the URLs?

Are the URLs currently still alive?
Do they exist in CommonCrawl?

(still crunching the numbers)

## Do we select the web domains in the baseline pipeline related to the URLs?

The baseline pipeline here is URL matching.

* Starting point: 490 (458 unique, 165 web domains)
* Loss: 67%
* Remaining: 164 URLs (50? unique web domains)

## Do we have the actual URLs in the web domain set?

* Starting point: 179 URLs (50 unique)
* Loss: almost 100%
* Remaining: a handful

There is something severely flawed here... Either CommonCrawl really does have hardly any of the URLs or the indices are buggy. I am waiting for Christian to figure this out.

## Do we extract the sentence pair?

For now, the starting point are the URLs from Linguee, for which we successfully downloaded HTML documents (file download word, French contains the matched word). We lose some URL pairs because the pages are Latin-1 encoded and grepping for the matched word (which is UTF-8) fails.

* URL pairs that are not PDF: 491 (459 unique)
* Crawled with non-empty response: 310 URL pairs (285 unique)
* Successfully crawled: 197 URL pairs (175 unique)
* Loss: 60%

Let's do some sentence extraction, and check 
* if we get a sentence pair with the key word
* if that matches what Linguee has
