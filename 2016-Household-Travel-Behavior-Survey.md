The 2016 Household Travel Behavior Survey project contains the delivered raw datasets, a Python project providing cleaned datasets, and SQL objects facilitating loading into SANDAGs SQL Server environment. 

The Python project also includes a utility to load the cleaned household travel behavior survey datasets into SANDAGs SQL Server environment. To run the project

* Pull the hhts repository from GitHub into your local environment making sure to select the release branch corresponding to the household travel behavior survey of interest
* Update the main.py file located in the python folder to point at the correct SQL Server instance and database containing the SQL objects created by the hhtbs2016Objects.sql file in the sql folder
* Use the environment.yml file located in the python folder to create the hhtbs2016 Python virtual environment and set as the project interpreter
* Run python\main.py directly from the python folder

Note that the Python project can be easily altered to output cleaned datasets to flat-file destinations instead of SANDAGs SQL environment.

## Python
| File | Description | 
| --- | --- |
| `environment.yml` | conda environment used to run python files |
| `main.py` | orchestrator file used to load cleaned datasets to SANDAGs SQL environment |
| `hhtbs2016Data.py` | class for all information and utilities to output cleaned 2016 Household Travel Behavior Survey datasets |

## SQL Tables and Views
| Name | Description | 
| --- | --- |
| `[hhtbs2016].[day]` | Table of series 13 TAZs identified as freight distribution hubs |
| `[rp_2021].[mobility_hubs]` | Table of series 13 MGRAs identified as mobility hubs |
| `[rp_2021].[particulate_matter_grid]` | Table holding a representation of the San Diego region broken into a square polygon grid |
| `[rp_2021].[results]` | Table holding results from 2021 regional plan measures |

## Output Datasets
| File | Description | 
| --- | --- |
| | |


<a href="#top">Go To Top</a>