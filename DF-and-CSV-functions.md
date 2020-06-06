### DF and CSV functions :

-   **LINKS:**              A list of all the e-paper vendors to be scraped.

-   ##### create_df(content_list) :
    -   **parameters:**     content_list - a list of list of headlines and newscontent of all links passed as a parameter.
    -   **return:**         df - A dataframe that contains the headlines and text of a news article under specific columns - Title, News. 
    -   **explaination:**   A pandas dataframe is created for data transformation and manipulation and also to store the scraped data in a database.


-   ##### df_to_csv(df, filename) :
    -   **parameters:**     df - dataframe to be written into csv.
                            filename - filename of the csv file.
    -   **return:**         None.
    -   **explaination:**   The dataframe passed into the function is written into csv


-   ##### create_csv() :
    -   **parameters:**     None.
    -   **return:**         None
    -   **explaination:**   Aggregator function for the module, connects the data from the previous module to create a dataframe and csv.
