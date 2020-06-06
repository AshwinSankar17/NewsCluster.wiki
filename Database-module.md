### Convert to DB :

-   ##### insert_to_db(tup) :
    -   **parameters:**     tup - a tuple containing the news headline and the body.
    -   **return:**         None.
    -   **explaination:**   The tuple containing the news headline and nody is passed as a parameter to be written to db. The tuple is read from the csv which was written in the previous module.


-   ##### to_database() :
    -   **parameters:**     None.
    -   **return:**         None.
    -   **explaination:**   Aggregator function for the module. Reads the csv file and inserts into csv by passing each row into the **insert_to_db** function as a tuple.


-   ##### print_db() :
    -   **parameters:**     None.
    -   **return:**         cursor object which can be printed on the console
    -   **explaination:**   Reads the database and returns a printable cursor object.


