The application must be able to ingest different data sources in order to enable complex data analisys. 

Sample dataset: https://github.com/romania/localitati/blob/master/orase.csv

MVP (No login will be required):
1. Application starts in a blank state showing the control to upload a file.
2. *CSV* file gets uploaded
3. Raw Data Processing
   1. Data is stored in the database in a standard application format
   2. Metadata Computation for each column
      1. Column Data Type
      2. Null Count
      3. Numeric meta: min, max, avg
4. After processing gets completed then the user has the option to view the data
5. Data Table interaction
   1. User is able to load the table metadata (not the content)
   2. User will see the first 100 rows in the table and table stats
   3. Data will be loaded asynchronous on chunks


To be defined:
 - Storage: SQL, NoSQL
 - Backend Components
 - Protocol
 - Interaction
 - Performance Considerations

Data Operations
  - upload
  - clone
  - filter (with drop)

Metadata column table
  - table
  - column
  - no_of_nulls
  - no_of_strings
  - no_of_integers

Metadata table
  - table
  - rows
  - date
