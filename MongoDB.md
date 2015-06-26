This page is going to hold the schema definition for the parsed products and any other stuff that needs to be persisted. We may eventually use MongoDB to even persist the computed data which can then be directly fed into elasticSearch and d3.js.

We will be using Robomongo to manage the MongoDB installation [http://robomongo.org/].
I will soon update some documentation on installing MongoDB on Windows and using RoboMongo to manage our DB on Mockus.

Please stay tuned to this page for schema and other Mongo related details. 

Initial level schema -

`/* 1 */`

`{`

    `"_id" : ObjectId("558cf3eb53ba7d2b80fe2f09"),`

    `"source" : "e-com-website",`

    `"prices" : {`

        `"Supplier-name-1 " : "Rs. 4,828",`

        `"Supplier-name-2" : "Rs. 4,850"`

    `},`

    `"date_published": "26-06-2015",`

    `"product_name" : "Microsoft Lumia 430\n(Black, 8 GB)"`

`}`
