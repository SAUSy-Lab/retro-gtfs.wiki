There are two main ways of accessing the code. You can either scrape the data first and process it later, or you can scrape and process at the same time. Either way, there is a little setup to do first. 

## Set up the database
You need a PostGIS-enabled PostgreSQL database set up. To create the necessary tables run [`create_nb_tables.sql`](https://github.com/SAUSy-Lab/retro-gtfs/blob/master/etc/create_nb_tables.sql). You will likely need to change the projection - make sure it is based in meters and appropriate to your agency's locale. You may change the table names if you like. 

## Create the configuration file
[`sample_conf.py`](https://github.com/SAUSy-Lab/retro-gtfs/blob/master/sample_conf.py) is a configuration file template. rename it to `conf.py` and fill in the details of your setup. Be sure to use the same meter-based projection which you used in the PostGIS setup in the previous step. Fill in the names of the PostGIS tables if you changed them. 

The `agency` field should contain the agency tag from the NextBus API. 

## Running `store.py`
`store.py` is responsible for scraping the API and storing the data. If you would like to process trips into GTFS in real-time, add the `doMatching` parameter, i.e. `python path/to/store.py doMatching`. If this is your first time running the script (in a while) you should also add the `getRoutes` parameter, which will pull down all the schedule information at the beginning. If this last parameter isn't specified, then every ending trip has a 0.1 probability of initiating a new request for that route's schedule information. In this way, we keep abreast of any changes to the schedule without unduly burdening the API. 

There is one further option: you can run store.py with the flag `truncateData`. This will eliminate any results of prior trip processing from the database, while retaining any recorded trips and schedule information. 

Trips will be stored in the database as they end. Until then, they are held in memory. Interrupting the script will result in some lost data - this is designed to run for days or weeks at a time without interruption. It's probably best to put it somewhere where it's internet connection won't be disturbed in any way. 

## Running `process.py`
`process.py` is for processing trips which are already stored in the database. 
