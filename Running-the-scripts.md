There are two main ways of accessing the code. You can either scrape the data first and process it later, or you can scrape and process at the same time. Either way, there is a little setup to do first. 

## Dependencies
* Python3
* Python shapely module
* PostGIS
* an [OSRM-backend](https://github.com/Project-OSRM/osrm-backend) server, local or otherwise


## Set up the database
You need a PostGIS-enabled PostgreSQL database set up. To create the necessary tables run [`create_nb_tables.sql`](https://github.com/SAUSy-Lab/retro-gtfs/blob/master/etc/create_nb_tables.sql). You will likely need to change the projection on each of the tables - make sure it is based in meters and appropriate to your agency's locale. You may change the table names if you like. 

## Set up OSRM
Have an [OSRM](http://project-osrm.org/) server running somewhere with data loaded for your area of interest. OSRM is configured with Lua files, and several of these come as defaults with OSRM. We have [`transit.lua`](https://github.com/SAUSy-Lab/retro-gtfs/blob/master/etc/transit.lua), a modified profile which works pretty well in cities with both streetcars and buses (tested on Toronto and San Francisco) or with buses only. You'll likely want to fiddle with this and get it optimized for your city.

## Create the configuration file
[`sample_conf.py`](https://github.com/SAUSy-Lab/retro-gtfs/blob/master/sample_conf.py) is a configuration file template. rename it to `conf.py` and fill in the details of your setup. Be sure to use the same meter-based projection which you used in the PostGIS setup in the previous step. Fill in the names of the PostGIS tables if you changed them. 

The `agency` field should contain the agency tag from the NextBus API. 

## Running `store.py`
`store.py` is responsible for scraping the API and storing the data. If you would like to process trips into GTFS in real-time, add the `doMatching` parameter, i.e. `python3 path/to/store.py doMatching`. If this is your first time running the script (in a while) you should also add the `getRoutes` parameter, which will pull down all the schedule information at the beginning. If this last parameter isn't specified, then every ending trip has a 0.1 probability of initiating a new request for that route's schedule information. In this way, we keep abreast of any changes to the schedule without unduly burdening the API. 

There is one further option: you can run store.py with the flag `truncateData`. This will eliminate any results of prior trip processing from the database, while retaining any recorded trips and schedule information. 

Trips will be stored in the database as they end. Until then, they are held in memory. Interrupting the script will result in some lost data - this is designed to run for days or weeks at a time without interruption. It's probably best to put it somewhere where it's internet connection won't be disturbed in any way. 

## Running `process.py`
`process.py` is for processing trips which are already stored in the database. 
There are three modes to choose from:
1. **single**: Do one trip at a time, identified by the trip_id. This is for debugging. 
2. **range**: Process a whole range of trip_id's in sequence. Trip_id's are generated sequentially as trips are stored, so this is more or less temporally ordered. This will prompt for a range of trip_id's separated by a colon e.g. `12:679`.
3. **route**: You may find that some quirk in the OSM data yields weird map-matching results for a whole route. Fix the data problem, restart OSRM, and rerun just the one route to see if better match results are produced. This will tell you how many trips the selected route has and ask for a range of them to process. To do them all, specify `0:n` where n is the number of trips. 

The last two options can run in parallel and will ask you how many multiprocessing processes you would like to allocate. If OSRM is running locally, you can go up to the number of processors on your computer. If OSRM is running remotely, your bottleneck will either be local or on the remote server. Choose appropriately. 