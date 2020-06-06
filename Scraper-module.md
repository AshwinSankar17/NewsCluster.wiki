### Scraper functions : 

-   ##### scrape_news_links(url) :
    -   **parameters:**    url - give root url of e-paper to scrape for article links.
    -   **return:**        links - returns the scraped article links from root fo e-paper.
    -   **explaination:**  This function takes the root of the e-paper to scrape for article links and returns a list of article links, so that further content scraping maybe done using the returned links.


-   ###### clean_text(text) :
    -   **parameters:**    text - rid the text of punctuation and convert every word to a single case, making it ready for clustering.
    -   **return:**        text - returns the cleaned text, i.e, the text without any punctuation and converted to lowercase.
    -   **explaination:**  This function cleans the text passed as a parameter and returns it ready for implementing the clustering algorithms on it. 


-   ##### get_content(links) :
    -   **parameters:**     links - give the scraped article list for scraping the headline and news content of the article.
    -   **return:**         content - a list of list of headlines and newscontent of all links passed as a parameter.
    -   **explaination:**   A list containing the links that were scraped in **scrape_news_links** is taken as a parameter and the content of the e-paper, i.e, headline and article body is put in a list which is appended in another list.
