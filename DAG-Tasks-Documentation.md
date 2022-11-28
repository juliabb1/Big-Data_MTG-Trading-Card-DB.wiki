# Magic DAG
The used ETL workflow tool is _Airflow_.
The Magic DAG is for extracting German mtg cards from an api to export the data in a mysql enduser database.

### Short Description
The DAG gathers data from api.magicthegathering.io and save the _raw_ JSON data in the HDFS.
This Data will be optimiced, reduced and cleand and then put into the _final_ directory in the HDFS.
Next, the MTG data will be exported to an end-user MySQL database.

## List of all Airflow Tasks
![BigData-Magic_DAG](https://user-images.githubusercontent.com/75852544/204384047-968afd90-b3e2-4d21-8048-59328712d657.png)


## The Airflow Tasks in details
| Task | description |
| -- | -- |
| t | t |
