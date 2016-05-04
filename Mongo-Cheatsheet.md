TODO: Work on this Wiki formatting!
* Backup database: 
    mongodump --out data/latest/ --db safe 
* Drop collection: 
    db.collection.drop()
* Get rid of a field from a collection (ex, removing AnalyticParams from Analytics):
    db.analytics.update({},{$unset: {analyticParams:1}},false,true)