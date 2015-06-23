This is perhaps the most important stage of the project where we will be loading the data via selenium web-driver. In list are 4 major e-comm portals from whom we will scrape some data. For the demonstration purpose we will be scraping minor amounts of data, while [DataCafe](http://www.datacahe.org) will be taking up this project at a higher level.

Scraped data will be eventually stored in the JSON format into the MongoDB and JAVA APIs will be offered to fetch the data later on. This space will discuss the JSON schema as well as the APIs schema. 

Main elements we are interested in are as below -
* Title,
* Seller and seller wise price,
* Overall rating,
* Review Comments and user making comments,
* Complete breadcrumb for categorization and recommendation,
* Key Features (again for categorization and recommendation)

Eventually JSON object has to be created for above details and persisted in MongoDB.