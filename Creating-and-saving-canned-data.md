Currently, there is a set of canned data in the database.  Running the db-fill script will populate the database with this canned data.  As a side note, this db-fill script is defined in package.json.

    npm run-script db-fill

Adding data to the canned data set can get kind of tedious.  Here is an explanation of how it is done.

First of all, there are certain things we DO NOT want to add to the canned data set.  The .gitignore file specifies all collections to ignore:

    data/latest/safe/dashboards.*
    data/latest/safe/charts.*
    data/latest/safe/system.indexes.bson
    data/latest/safe/visualizations.bson
    data/latest/safe/visualizations.metadata.json

Here are the collections we do want to add to the canned data set:

    analytics
    sources
    visualizationtypes
    <actual data for the source> 
    # This is stored in a table that has a name matching the _id field of the source table for which it cooresponds

When you are ready to update the canned data set, first, make sure there isn't any extraneous data in your database for the collections we are saving off.  This is important, otherwise, the canned data set will get cluttered.  Once you have made sure your data is clean, do the following:

    cd /path/to/safe-rest
    rm -rf data/latest/safe
    mongodump --out data/latest/ --db safe 

Now the canned data is updated.  Commit changes to the files in data/latest/* and push!
