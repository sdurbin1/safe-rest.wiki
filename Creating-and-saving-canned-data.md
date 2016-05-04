Currently, there is a set of canned data in the database.  Running the db-fill script will populate the database with this canned data:

    npm run-script db-fill

Adding data to the canned data set can get kind of tedious.  Here is an explanation of how it is done.

First of all, there are certain things we DO NOT want to add to the canned data set.  There are certain things we do want to add to the canned data set.  To prevent unwanted collections form being added to the canned data set, the .gitignore file specifies all collections to ignore:

    data/latest/safe/dashboards.*
    data/latest/safe/charts.*
    data/latest/safe/system.indexes.bson
    data/latest/safe/visualizations.bson
    data/latest/safe/visualizations.metadata.json