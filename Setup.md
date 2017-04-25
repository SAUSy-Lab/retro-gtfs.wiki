To get this running, you need to do a few things first:

1. Have a PostGIS enabled PostgreSQL database running somewhere. Create the necessary tables using `etc/create_nb_tables.sql`.

2. Make sure you have the following Python Packages installed: threading, shapely, requests, psycopg2

3. Have an [OSRM](http://project-osrm.org/) server running somewhere with data loaded for your area of interest. OSRM is configured with Lua files, and several of these come as defaults with OSRM. We have supplied in `ect/transit.lua` a modified profile, that works (well enough) for transit in Toronto, letting us route on both streets and tram tracks. This works well for us, but you'll probably want to fiddle with this and get it optimized for your city.

4. Enter the connection details for both of the above into `conf.py`. 

Start storing data by calling `store.py`. If you need to get route information yet, add the extra argument `getRoutes`.

    python store.py getRoutes