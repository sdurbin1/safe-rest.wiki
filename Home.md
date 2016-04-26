### Release Notes TBD 

Don't follow these instructions yet.
db.analyticparams.drop()
db.fields.drop()

###  Release Notes 4/25/2016

Pushed to master on 4/25/2016.  The latest commit (bd45350), contains code to close Issue #21, Rename Charts to Visualizations.  In order to ensure the data in your mongodb instance is clean, perform the following steps after pulling the latest commit.  Note:  If you have added additional data to the visualizations collection or the analytics collection, you will have to manually re-add.  If you have never ran the "npm db-fill" script before, you can skip all of this, and just run the npm db-fill script.

* Go into the mongo shell
* Run: use safe
* Run: db.visualizations.remove({})
* Run: db.analytics.remove({})
* Exit from the mongo shell
* Run: npm run-script db-fill 