## Create a table

1. Navigate to the DynamoDB console and select Create Table
2. Enter a name for the table
3. Add a partition key which is used to hash each entry and retrieve data later on
4. Optionally, add a sort key for better search methods
5. Select Create

## Writing to the table

After creating the table, view it and select Explore Table Items. Here we can create items. The partition key and sort key are required for each entry, but more attributes can be inserted from a variety of data types. The table below was made using Strings and Numbers.

> <img src=https://github.com/user-attachments/assets/f33376cc-ac70-44d8-8150-a7630dfa69cc width=700>
>
> _Creating entries in the music table_

## Query Data

AWS can be very intuitive when querying databases such as DynamoDB. For example, it tells you which keys were created for hashing entries and therefore can be queried. In the query menu (make sure to select query and not scan), we can select which table, key, and which attributes to display once the query is run.

> <img src=https://github.com/user-attachments/assets/4258fe4f-6096-482b-86a7-6e5995ae67cf height=700>
> 
> _Querying data in the music table_

## Using global secondary indices

In addition to a primary keys, we can create an index to allow us to run another query against more attributes. To do so, go back to the music table itself and select the indexes tab. Here, enter more attributes that are part of the music database! For now, leave the rest of the settings default.

> <img src=https://github.com/user-attachments/assets/747409c3-0508-48e4-a436-6d564fcfbca9 width=600>
>
> _Using an indexed key to query instead of primary key_


















