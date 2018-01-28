Name: Sneha Mishra  
Class ID: 21  
Email: smccr@mail.umkc.edu  
Professor: YugYung Lee  
[MyGitHub](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/wiki/Home/)  

Technical Partner: Cameron L'Ecuyer  
Class ID: 17  
Email: cjlth5@mail.umkc.edu  
Professor: YugYung Lee  
[GitHub](https://github.com/camlecuyer/CS5551_ICP_LEcuyer/wiki/ICP_Tutorial_2)

# Objective for ICP 2:  
Create a single page web application that returns the current weather of the user selected location.  

# Features:  
1. This page has two text fields that takes input state code and city name, for example: MO & Kansas City 
2. Display weather details of this city like temperature, wind, pressure, humidity etc.

# Steps:  
In this exercise we access data (from a third party site - Weather Underground) and render views from an APIs.
Below are the steps performed for the exercise.

## Step 1:  
 In order to use the Wunderground API, you first need your own an API key. Getting an API key is easy and free.
      a) Go to wunderground.com/weather/api/?MR=1 link.
      b) Click “Sign Up for FREE!”.
      c) Select the free Stratus Plan and you get 500 API calls per day for zero dollar.
      d) Your key will look something like: fc-----------31d.

Use this key to make an API to Wunderground in the following format:

![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/Screen%20Shot%202018-01-27%20at%208.05.50%20AM.png)

The API returns JSON in the form : 

![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/Screen%20Shot%202018-01-27%20at%207.17.30%20AM.png)

## Step 2:  
Now we need to write a script to fetch the useful info from it, and display it on our created html page.
The html and the script code looks like this.

       a) Script: 
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/Screen%20Shot%202018-01-27%20at%206.58.40%20AM.png)

       b) html:
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/Screen%20Shot%202018-01-27%20at%206.58.57%20AM.png)

## Step 3:  
The output looks as below.
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/Screen%20Shot%202018-01-27%20at%206.57.50%20AM.png)

# Results:  
The Output of the code looks like this.  
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/Start%20Up%20page.png)

## Search result 1: 
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/output1.png)  
## Search result 2: 
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/output2.png)  
## Search result 3: 
![](https://github.com/SnehaMishra28/CS5551_SnehaMishra_InClassProgramming/blob/master/ICP2/output3.png) 

# References:
To get the work done, we used the examples from: 
1. https://jsfiddle.net/meghanagabhushan/t0fn3a6h/ as a base.
2. https://www.wunderground.com/ for apis as well as search results.