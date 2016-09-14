Currently, we have a set of data used to seed our database. This data is stored in data/safe. Each collection is stored in a separate json file. Here are the scripts that are used to manage that seed data:

    ./scripts/db/dropDb.sh <DB NAME> #Removes all collections from <DB NAME>
    ./scripts/db/exportDb.sh <DB NAME> #Removes all json files from data/safe and re-creates json file by exporting each collection from mongo
    ./scripts/db/importDb.sh <DB NAME> #Populates database with seed data. You probably won't use this script directly, instead you will use:
    ./scripts/db/resetDb.sh <DB NAME> #Drops database, and then populates database with seed data
