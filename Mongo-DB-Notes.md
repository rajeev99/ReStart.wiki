## General commands:
1. Download Mongo DB Package via brew-
>brew tap mongodb/brew

2. Install mongo DB on Mac-
>brew install mongodb-community@6.0

3. Start Mongo DB on mac-
>brew services start mongodb/brew/mongodb-community@6.0

4. Import Data file to Mongo DB
>mongoimport --db=cooker --jsonArray recipes.json

5. SHow Databases and collections-
>show dbs;> show collections;
6. Switch to a specific database or create a new database
>use cooker;

7. Exit from database-
>exit;

8. Start Mongoshell
>mongosh

9. Insert a new document to collection-
cooker> doc = {"title":"tacos", "desc": "Yummie Tacos", "cook_time":20}
{ title: 'tacos', desc: 'Yummie Tacos', cook_time: 20 }
cooker> db.tacos.insertOne(doc)

10. get the name of current database-
>db.getName();

11. Create a new blank collection-
>db.cool_new_stuff.insertOne({});

## Queries-
1. Find documents on one filter condition -
>cooker> db.recipes.find({"title":"Tacos"})

2. Find documents on two filter condition with AND-
>cooker> db.recipes.find({"title":"Tacos", "cook_time":20})

3. Find document on a filter condition and list only a specific field ("title")-
>cooker> db.recipes.find({"title":"Tacos"},{"title":1}

4. Find document on a filter condition and list fields except a specific ones-
>cooker> db.recipes.find({"title":"Tacos"},{"title":0}

5. Use Rg Exp to filter-
>cooker> db.recipes.find({"title":{$regex : /taco/i}},{"title":1})

6. Sort, Skip, Limit-
>db.recipes.find({},{"title":1}).sort({"title":-1}).skip(1).limit(2)
This will show only Titles, sorted in reverse order by Title skipping 1st document and show only top 2 documents.

7. Filters - For Greater Than, Less Than or Less than equal to, Mongo use notation like $lt, $gt, $lte.
>db.recipes.find({"cook_time": {$lte : 30}},{"title":1})

8. Query with multiple filters with AND operation-
>db.recipes.find({"cook_time": {$eq : 20}, "prep_time": {$gt : 10}},{"title":1})

9. Query with multiple filters with OR operator-
>db.recipes.find({$or : [{"prep_time": {$eq : 20}, "prep_time": {$eq : 10}}]},{"title":1})

10. Query to filter on Array fields, single value condition check-
> db.recipes.find({"tags": "fish"},{"title":1})

11. Query to filter on Array fields, multiple value condition check- 
> db.recipes.find({"tags": {$all : ["fish","grill"]}},{"title":1})

12. Query to filter on Array fields, multiple value condition check with OR- 
> db.recipes.find({"tags": { $in : ["fish","grill"]}},{"title":1, "tags":1})

13. Use dot notation to get into a field-
>db.recipes.find({"[ingredients.name](http://ingredients.name/)": "egg"},{"title":1,"ingredients":1})

## Update Queries ($set, $unset, $inc)
1. Update one document-
> db.examples.updateOne({"title":"Pizza"},{$set : {"title":"Thin Crust Pizza"}})

2. Set (Upsert) a new field-
> db.examples.updateOne({"title":"Thin Crust Pizza"},{ $set : {"vegan":false}})

3. Unset (Remove) a field-
> db.examples.updateOne({"title":"Thin Crust Pizza"},{ $unset : {"vegan":1}})

4. Increment an integer value-
> db.examples.updateOne({"title":"Tacos"},{$inc : {"likes_count": 1}})

5. Push to array in a document (Append a value to th end)-
> db.examples.updateOne({"title":"Tacos"},{$push : {"likes": 60}})

6. Pull from an array (Remove value from the end-
> db.examples.updateOne({"title":"Tacos"},{$pull : {"likes": 415}})

7. Delete a document-
> db.examples.deleteOne({_id: ObjectId('5ee69d943260aab97ea0d58d')})

8. Display results in a better way via "mongosh"-
> const results=db.recipes.find({},{title: 1, prep_time: 1, _id: 0}).toArray()
> console.table(results)\
┌─────────┬────────────────────────┬───────────┐\
 │ (index) │ title                  │ prep_time │\
├─────────┼────────────────────────┼───────────┤\
│ 0       │ 'Maple Smoked Salmon'  │ 15        │\
│ 1       │ 'Brown Sugar Meatloaf' │ 12        │\
│ 2       │ 'Chicken Soft Tacos'   │ 10        │\
│ 3       │ 'Zucchini Brownies'    │ 12        │\
│ 4       │ 'Tacos'                │ 10        │\
│ 5       │ 'Pancakes'             │ 10        │\
│ 6       │ 'Apple Pie'            │ 25        │\
└─────────┴────────────────────────┴───────────┘\
## Index:
1. Explain plan-
> db.recipes.find({"cook_time":10},{"title":1}).explain("executionStats")

2. Get Indexes-
> db.recipes.getIndexes()

3. Create Index-
> db.recipes.createIndex({"title":-1})

4. Drop Index-
> db.recipes.dropIndex({"title": -1})

## Different Collections-
1. Create a Capped collection- 
> db.createCollection("error_log", {capped: true, size: 10000, max: 10000}

2. Time Series collection

3. Smart Grill

## GridFS
1. Put Mongo Files into GridFS-
> mongofiles put apple-pie.jpg --db=files

2. List files from GridFS-
> mongofiles list --db=files --quiet