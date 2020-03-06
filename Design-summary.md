# Design summary

Mainly, our project contains three parts, namely activity, tools, data.
![1](uploads/7204a3cf6da7202a4add1de68efd84d5/1.PNG)


We implemented some design patterns in the project, for example Singleton Pattern.
![2](uploads/771181876a9a8b6e1edc08c0056f7285/2.jpg)
 



## Activity

### 1.1   MainActivity
![3](uploads/1b9a1083e33484e375080af62631321f/3.png)
 



### 1.2   FavoriteActivity
![4](uploads/429d7b1baa356fc24779aaed5bb15a40/4.png)
 



 

### 1.3   WebViewActivity
![5](uploads/b8a36bf562e9a601c773aa5c32f2047e/5.png)

 

### 1.4   AddSiteShowActivity
![6](uploads/70c98a89f4bc69ae9e7ceff5c09909e6/6.png)
 



### 1.5   RSSFeedShowActivity
![7](uploads/3c6b27a68617e074c0b2194b57b8114d/7.png)
 


 

## Tools

### 2.1   DataTimeAdapter

Adjust the format of time

### 2.2   FavouritesAdapter

Set a style for Favouties screen shown by favourites_layout. It is a bridge between UI and data

### 2.3   FunctionContainer

Save some general functions

### 2.4   RSSFeedParser

Parser information from xml url

### 2.5   SlideLayout

Set a self-defined slideLayout style for list view

### 2.6   SortAndFilterAdapter

 Contains all the methods of sort, search and filter



## Data

### 3.1.  My Application

 Save all the global variables and in the whole android application

### 3.2.  RSSElement

A self-defined class representing RSS elements in the real world. It helps to save and get information