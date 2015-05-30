# Welcome to the mtma_bitext wiki!

# Linguee Recall Study

Initially, I selected 68 French words that occur 10 times in news2014.fr (I could select many more), and crawled them with Linguee. This gave me 736 URL pairs, along with aligned sentence fragments. The goal of the study is to find out how many of these we crawl with our baseline pipeline, so we have a sense of where we lose the most, and hence we could get the largest gain by better methods.

* `ssh syn`
* `cd /home/pkoehn/statmt/project/crawl/linguee` 
* `./crawl-lingue.perl LANGUAGE < LANGUAGE-unknown-freq10.word-list`
* `./get-urls-from-linguee.perl LANGUAGE > LANGUAGE-unknown-freq10.info`

Runs:
* 68 French words, 736 URL pairs
* 660 French words, 6424 URL pairs, 2171 unique web domains

### PDF files

245 of the 736 URLs point to pdf files. These are not in CommonCrawl.

* Total number of URLs: 736 (646 unique)
* Loss: 33%* 
* Remaining: 491 (459 unique)

## Can we get all the Linguee data from CommonCrawl?

This analysis is based on the first run with 68 French words, resulting in 736 URL pairs.

### Do we have the URLs in CommonCrawl?

Use the fancy querying interface http://statmt.org:8030/query_domain?domain=URL

* Starting point: 456 URL pairs (note: just not all processed)
* Found English URLs: 36 URLs (92% loss)
* Found French URLs: 23 URLs (95% loss)
* Found both URLs: 13 URLs (97% loss)

So, that's not so good.

This is currently the main bottleneck. We probably have to crawl ourselves, and use CommonCrawl only as means to find promising sites.

### Do we have any pages from the same web domain in CommonCrawl?

* Starting point: 491 French URLs (246 unique web domains)
* Loss: 15%
* Found domain in CommonCrawl: 417 URLs (184 unique web domains)

### Do we select the web domains in the baseline pipeline related to the URLs?

The baseline pipeline here is URL matching.

* Starting point: 490 (458 unique, 165 web domains)
* Loss: 67%
* Remaining: 164 URLs (50? unique web domains)

## Component Testing: Document Alignment and Sentence Alignment in Bitextor

For now, the starting point are the URLs from Linguee. We first check if these are still alive, so we crawl them. For the ones for which we downloaded HTML documents, we check if the French contains the matched word - basic but reliable sanity check, since the French words are rare. We lose some URL pairs because the pages are Latin-1 encoded and grepping for the matched word (which is UTF-8) fails.

* `download-urls.perl LANGUAGE`
* `check-downloaded-html-for-key-word.perl > LANGUAGE-unknown-freq10.crawl-check
* URL pairs: 6424 (4917 unique)
* URL pairs that are not PDF: 4473 (3573 unique, 1496 unique web domains)
* Crawled with non-empty response: 2974 URL pairs (2325 unique, 879 unique web domains)
* Successfully crawled: 1761 URL pairs (1375 unique, 448 unique web domains)
* Loss: 61% (62%, 71%)

For these 1761 URLs, we completely crawl the 448 web domains (using Bitextor / httrack). 

Of these 448 unique domains:
* we excluded some since they are way too big: Canadian Parliament (265 URLs) and Europarl/europa.eu (253 URLs).
* we excluded some because the French and the English have different domains

This leaves 51 domains.

### Are aligned web pages under the same web domain?

Most, yes. Over 90%. And the rest are similar.

* Total number of URLs: 197 URL pairs (note: earlier numbers)
* Web pages under same domain: 181 URL pairs
* Not on same domain: www.fifa.com ne fr.fifa.com, eng.royalcanin.com ne www.royalcanin.com, www.uefa.com ne fr.uefa.com, voilesnews.fr ne www.voilesnews.fr, www.nintendo.fr ne www.nintendo.co.uk, www.nintendo.fr ne www.nintendo.pt, www.marcmaison.com ne www.marcmaison.fr

### Document alignment

The task of document alignment is to find the URL pair (that we know from Linguee) in the full crawl of the web site. 

* `crawl-single-domain-linguee-matches.perl LANGUAGE`
* `check-linguee-matches-in-site-downloads.perl LANGUAGE > result-check-linguee-matches-in-site-downloads-LANGUAGE`
* `stage 1` Starting point: 1761 URL pairs (1375 unique, 448 unique web domains)
* `stage 2` Different web domains for source and target removed: 1591 URL pairs (1245 unique, 395 unique web domains)
* `stage 3` Big web domains removed: 881 URL pairs (741 unique, 389 unique web domains)
* `stage 4` Crawling completed: 872 URL pairs --- temporary loss
* `grep -v ^CH result-check-linguee-matches-in-site-downloads-LANGUAGE | wc`
* Both URLs found in domain: 490 URL pairs
* `run-bitextor-on-all-domains.perl LANGUAGE`
* Bitextor finished document alignment: 446 URL pairs --- temporary loss

Task definition:
* Given the site crawls in `/home/pkoehn/statmt/project/crawl/data/site-crawls` (Valhalla)
* Align the web pages for each site
* Answer key: `grep -v ^C /home/pkoehn/statmt/project/crawl/data/result-check-linguee-matches-in-site-downloads-LANGUAGE` 

Bitextor performance:
* `evaluate-bitextor-document-align.perl`
* Correct: 192 (43%)
* Wrongly aligned: 52 (12%)
* Not aligned: 202 (45%)

Bitextor misses obvious URL patterns:
* www.fasska.com/fr/Home004f.html - www.fasska.com/en/Home004f.html
* bugadacargnel.com/fr/pages/artistes73ef.html - bugadacargnel.com/en/pages/artistes73ef.html

The 'unaligned' may be due to boilerplate removal, which removes everything and then de-duplicates pages.

### Error sources

Only documents that are detected to be authored in different languages may be aligned. 

Setup: Extract text from both sites (only preprocessing unicode normalization/sanatization), classify text spans, remove spans that are not en/fr, take most common language as 'document language'. If both pages are classified to be of the same language that's a loss, otherwise a win. 

* One document classified as EN the other as FR: 474 (96.7%)
* Both in the same language: 16 (3.3%)

Note: Bitextor might be better or worse due to tika/boilerpipe and document level language classification as opposed to classifying spans. We can get that information from the .lett files.

### URL Matching

Using exactly the same stripping as in the "Dirt Cheap"-paper we match 162 (33%) pairs, after removing "//" from paths 174 (35.5%). The latter matches correctly the case of _bla.com/index_ and _bla.com/fr/index_.

Attention: This is by matching the original URLs that are kept in a comment of the end of the downloaded HTML files.

### Sentence Alignment

Given document pairs from Linguee, can we extract the same sentence pair?

Starting point are the URLs for which we crawl valid HTML pages from the web. On these we run the Bitextor sentence alignment pipeline.

`/home/pkoehn/statmt/project/crawl/linguee/evaluate-bitextor-sentence-aligment.perl`

Evaluation gives full credit for cases where sentence fragments are partial matches, e.g.,
* Linguee: _The big man has a funny nose._
* Bitextor: _The big man has a funny nose. Really._

Bitextor performance:
* Correctly aligned: 136/212 (64%)

