# Magic DAG
The used ETL workflow tool is _Airflow_.
The Magic DAG is for extracting German mtg cards from an api to export the data in a mysql enduser database.

### Short Description
The DAG gathers data from api.magicthegathering.io and save the _raw_ JSON data in the HDFS.
This Data will be optimiced, reduced and cleand and then put into the _final_ directory in the HDFS.
Next, the MTG data will be exported to an end-user MySQL database.

## List of all Airflow Tasks
![BigData-Magic_DAG](https://user-images.githubusercontent.com/75852544/204385876-4b51e3b6-4aa0-493c-b4cc-7c2ebf32cf21.png)

## The Airflow Tasks in details

### Beginning Path
| Task | description |
| -- | -- |
| create_import_directory | Task to create the directory "mtg" in "home/airflow" |
| clear_import_directory | Task to empty the directory "mtg" in "home/airflow" |
| download_mtg_cards | Task to download all mtg_cards and mtg_foreign_cards |
| add_JAR_dependencies | Task to add Jar dependencies. Expand the functionality of commands on a hive db |

### Path for mtg cards (non Foreign, English only)
| Task | description |
| -- | -- |
| mkdir_hdfs_mtg_cards_dir | Task to create a directory ('/user/hadoop/mtg/raw/mtg_cards/[year]/[month]/[day]/') in the hdfs for the mtg cards |
| upload_mtg_cards_to_hdfs | Task to upload the mtg cards json files ('home/airflow/mtg/mtg_cards_*.json') from the airflow directory into the hadoop file system ('/user/hadoop/mtg/raw/mtg_cards/[year]/[month]/[day]/mtg_cards_*.json') |
| drop_mtg_cards_table | Task to drop the hive table mtg_cards |
| create_mtg_cards_table | Task to create the hive table mtg cards |
| add_partition_mtg_cards_table | Task to Task to add a partition into the hiveSQL table mtg_cards. It will be partitioned after the date |

### Path for mtg foreign cards (non English only)
| Task | description |
| -- | -- |
| mkdir_hdfs_foreign_cards_dir | Task to create a directory ('/user/hadoop/mtg/raw/mtg_foreign_cards/[year]/[month]/[date]') in the hdfs for the mtg foreign cards |
| upload_foreign_cards_to_hdfs | ask to upload the mtg foreign cards json files ('home/airflow/mtg/mtg_foreign_cards_*.json') from the airflow directory into the hadoop file system ('/user/hadoop/mtg/raw/mtg_foreign_cards/[year]/[month]/[day]/mtg_foreign_cards_*.json') |
| drop_foreign_cards_table | Task to drop the hive table mtg_foreign_cards |
| create_foreign_cards_table | Task to create the hive table mtg mtg_foreign_cards |
| add_partition_mtg_foreign_cards_table | Task to Task to add a partition into the hiveSQL table mtg_foreign_cards. It will be partitioned after the date |


