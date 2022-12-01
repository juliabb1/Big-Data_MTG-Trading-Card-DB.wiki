# Magic DAG
The used ETL workflow tool is _Airflow_.
The Magic DAG is for extracting German mtg cards from an api to export the data in a mysql enduser database.

### Short Description
The DAG gathers data from api.magicthegathering.io and save the _raw_ JSON data in the HDFS.
This Data will be optimiced, reduced and cleand and then put into the _final_ directory in the HDFS.
Next, the MTG data will be exported to an end-user MySQL database.

## List of all Airflow Tasks
![image](https://user-images.githubusercontent.com/75852544/204913842-9fc7cec5-be75-42bf-813d-cdcc8511a654.png)

## The Airflow Tasks in details
### Beginning Path
Creating and emptying directories in airflow.
Downloading all mtg cards from the API and adding JAR dependencies.
| Task ID | description |
| -- | -- |
| create_import_directory | Task to create the directory "mtg" in "home/airflow" |
| clear_import_directory | Task to empty the directory "mtg" in "home/airflow" |
| download_mtg_cards | Task to download all mtg_cards and mtg_foreign_cards |
| add_JAR_dependencies | Task to add Jar dependencies. Expand the functionality of commands on a hive db |

### Path for mtg cards (non foreign cards, English only)
Make directories in HDFS partitioned by the current date and load the downloaded mtg cards into a partitioned hive table.
The table is also partitioned by the current date.
| Task ID | description |
| -- | -- |
| mkdir_hdfs_mtg_cards_dir | Task to create a directory ('/user/hadoop/mtg/raw/mtg_cards/[year]/[month]/[day]/') in the hdfs for the mtg cards |
| upload_mtg_cards_to_hdfs | Task to upload the mtg cards json files ('home/airflow/mtg/mtg_cards_*.json') from the airflow directory into the hadoop file system ('/user/hadoop/mtg/raw/mtg_cards/[year]/[month]/[day]/mtg_cards_*.json') |
| drop_mtg_cards_table | Task to drop the hive table mtg_cards if it exists |
| create_mtg_cards_table | Task to create the hive table mtg cards |
| add_partition_mtg_cards_table | Task to Task to add a partition into the hiveSQL table mtg_cards. It will be partitioned after the date |

### Path for mtg foreign cards (non English only)
Make directories in HDFS partitioned by the current date and load the downloaded mtg foreign cards into a partitioned hive table.
The table is also partitioned by the current date.
| Task ID | description |
| -- | -- |
| mkdir_hdfs_foreign_cards_dir | Task to create a directory ('/user/hadoop/mtg/raw/mtg_foreign_cards/[year]/[month]/[date]') in the hdfs for the mtg foreign cards |
| upload_foreign_cards_to_hdfs | ask to upload the mtg foreign cards json files ('home/airflow/mtg/mtg_foreign_cards_*.json') from the airflow directory into the hadoop file system ('/user/hadoop/mtg/raw/mtg_foreign_cards/[year]/[month]/[day]/mtg_foreign_cards_*.json') |
| drop_foreign_cards_table | Task to drop the hive table mtg_foreign_cards if it exists |
| create_foreign_cards_table | Task to create the hive table mtg mtg_foreign_cards |
| add_partition_mtg_foreign_cards_table | Task to Task to add a partition into the hiveSQL table mtg_foreign_cards. It will be partitioned after the date |

### End Path
Creates a reduced_cards table in Hive with the enhanced data.
The table only containing German cards and their name, multiverseid and imageUrl. 
The imageUrl can't be empty.
#### Tasks involving reduced_cards table in Hive
| Task ID | description |
| -- | -- |
| drop_reduced_hiveSQL_cards_table | Task to drop the hive table reduced_cards if it exists |
| create_hiveSQL_cards_reduced | Task to create the hive table cards_reduced in '/user/hadoop/mtg/final/cards' |
| hivSQL_write_cards_reduced_table | Task to overwrite the hive table cards_reduced. It will contain all the German mtg cards with an available imageUrl |

#### Tasks involving the export of the data from Hive to MySQL 
Creates a mtg_cards table in MySQL with the enhanced data.
The table only containing German cards and their name, multiverseid and imageUrl. 
The imageUrl can't be empty.
| Task ID | description |
| -- | -- |
| mySQL_create_mtg_database | Task to create a mysql database called mtg |
| drop_mysql_mtg_cards_table | Task to drop the MySQL table mtg_cards if it exists |
| mySQL_create_mtg_cards_table | Task to create a mysql table called mtg_cards | 
| load_data_hive_to_mysql_mtg_cards | Task to load the data from the hive table mtg_reduced into the mySQL table mtg_cards |