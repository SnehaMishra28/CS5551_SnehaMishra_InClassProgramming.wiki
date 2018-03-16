Name: Sneha Mishra  
Class ID: 21  
Email: smccr@mail.umkc.edu  
Professor: YugYung Lee  
[MyGitHub](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/wiki/In-Class-Programming-%239) 

Technical Partner: Cameron L'Ecuyer  
Class ID: 17  
Email: cjlth5@mail.umkc.edu  
Professor: YugYung Lee  
[GitHub](https://github.com/camlecuyer/CS5551_ICP_LEcuyer/wiki/ICP_Tutorial_9) 

# Objective
Create a NodeJS Application that can insert and retrieve data from a MongoDB database

# Features
1. Create a new database in your Mlab account and add a user 
1. Create a document and insert in to the database
1. This Document should have fields as User ID, First Name, Last Name, Mobile Number and City
1. Search the database using the phone number and display the result in the Console

# Steps
## Step 1: Install the necessary modules
### mongodb
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/installMongodb.png)

### assert
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/installAssert.png)

### body-parser
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/installBodyParser.png)

### cors
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/installCors.png)

### express
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/installExpress.png)

## Step 2: Setup a MongoLab account and database
### Create MLab Account
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/createMLabAccount.png)

### Confirm Order
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabOrderConfirmation.png)

### Select the Plan Type and the region
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabAccountType.png)

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabSelectRegion.png)

### Check the API Key access
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabAPIKey.png)

### Enable the API key access
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabEnableAccess.png)

### Create a new Database
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabAccount.png)

![](![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabDatabase.png))

### Add new collection
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabAddCollection.png)

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabCollection.png)

### Add new user
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabRootCreation.png)

![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/mLabRoot.png)

## Step 3: Update the code for desired output
### Update the HTML page
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/indexHtmlCode.png)

### Update the index.js file
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/indexJsCode.png)

### Update the Server (mongo.js) code
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/MongoCodeSnippet.png)

## Step 4: Updated Database
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/DatabaseUpdated1.png)

## Step 5: Error faced
Needed to convert the JSON file correctly before use.
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/error1.png)

### Data received by the server was null, needed to update the correct data type before passing it to server.
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/error2.png)

# Results  
### Output 1: 
### Login Page  
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/OutputLoginPage.png)

### Text search page
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/TextSearch.png)

### Output 2: Database updated
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/DatabaseUpdated2.png)  

### Result of the text search of contacts
![](https://github.com/SnehaMishra28/AdvanceSoftwareEngineering_CS5551_Spring2018/blob/master/ICP/ICP9/Document/outputContactTextSearch.png)

# References 
https://stackoverflow.com/questions/47662220/db-collection-is-not-a-function-when-using-mongoclient-v3-0/47662979