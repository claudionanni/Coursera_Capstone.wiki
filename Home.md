# IBM - Data Science - Capstone Project

##  1. Introduction/Business Problem 

The utility of this project is explained here.

**Who will benefit from this project?**

* Remote workers
* Business Travelers
* International Students
* Artists
* Others

**How can this project help?**

This project aims to find similarities between neighborhoods among different cities.


**Why that helps?**

As Remote Worker I like to travel in different cities and one of the main problems in choosing the place to stay is to know what neighborhood would be right for me.
It's most of the times a jump in the dark or it needs an extensive online research and study spending days to study one city and understand it's structure and neighborhoods.


**How does it work?**

We use K-Means unsupervised algorithm.
In this project we use the venues types for finding similarities among neighborhoods.
Hotels, Restaurants, Bars, Sport venues, Parks, Beach, Art, Museums.
When you apply this project to at least two different cities clustering will be done across cities so that you can find "twin" neighborhoods among cities.
Ideally you would put into your set of cities one city that you know well, in this way your extra knowledge of the city will help you understand how good is the algorithm and also understand what kind of neighborhood is in the same cluster label in other cities. 


## 2. Data

**What data will we use?**

### Neighborhood names

I used the official Spanish Government portal.
For barcelona I use the api directly, for madrid the data is a cumbersome xls file so I downloaded it, cleaned and uploaded to my github.

The data looks like:

* ` 	Neighborhood`
* ` 13	Baró de Viver`
* ` 14	Bon Pastor`
* ` 15	Can Baró`
* ` 16	Can Peguera`
* ` 17	Canyelles`


### Location


geopy geocoder is used for the coordinates

Data looks like:

* `	Neighborhood	Latitude	Longitude`
* `0	Palacio	       40.415129	-3.715618`
* `1	Embajadores	40.409681	-3.701644`
* `2	Cortes	       40.414779	-3.697584`
* `3	Justicia	40.423957	-3.695747`
* `4	Universidad	40.425409	-3.705989`


### Venues info

Foursquare API is used to find the venue around each neighborhood

Then the most frequent venues are found for each neighborhood, data can look like:

`----Antiga Esquerra de l'Eixample----`

*          `venue  freq`
* `0   Restaurant  0.35`
* `1          Bar  0.14`
* `2  Supermarket  0.13`
* `3        Hotel  0.08`
* `4    Fast Food  0.07`


`----Baró de Viver----`

*               `venue  freq`
* `0        Restaurant  0.27`
* `1       Supermarket  0.18`
* `2  Toy / Game Store  0.09`
* `3         Fast Food  0.09`
* `4         Pet Store  0.09`


`----Bon Pastor----`

*                            `venue  freq`
* `0                     Restaurant  0.50`
* `1                    Supermarket  0.17`
* `2             Athletics & Sports  0.17`
* `3                            Bar  0.17`
* `4  Paper / Office Supplies Store  0.00`

### 2.1 Tuning of the algorithm 

### Tuning 1

The algorithm main tuning parameters are:

1) Number of top venues to consider
2) Number of clusters

I have extensively tested it trying hundreds of tuning on a city that I know well, Barcelona.

In my tests the ranges that better work are:

number_of_venues=[4-8]
k=[5-12]

The reason of not so many venue categories is that there are a few categories that take most of percentage.

### Tuning 2

The pure Foursquare categories are too fragmented differentiating all kind of different restaurants,
that is not helpful in my opinion because we would not differentiate in practice neighborhoods based on the type of cusine normally.
So I have grouped some categories to remove that noise and give strength to categories.


### Tuning 3 - Optional, depends on cities. Using it for Madrid and Barcelona

I have noticed that: Bar, Restaurant, Supermarket are omnipresent, they are in the top three venue categories of almost all clusters in the city so I considered they don't help in differentiating, this resulted after extensive testings.
So for the Cities of Madrid and Barcelona I have removed them.
Spanish cities are full of bars and restaurants in each and every neighborhood. and supermarket as well, this might be common to many more cities.


### 2.2 Example of clustered neighborhoods

* `51	BARCELONA | Antiga Esquerra de l'Eixample	Hotel	Sport	Bakery	Garden	Transport	Gourmet Shop	Lounge	Diner`
* `55	BARCELONA | la Dreta de l Eixample	Hotel	Plaza	Bookstore	Sport	Beauty Salon	Record Shop	Clothing Store	Boutique`
* `62	BARCELONA | la Nova Esquerra de l Eixample	Hotel	Scenic Lookout	Liquor Store	Bakery	Cosmetics Shop	Bookstore	Sport	Beer`
* `64	BARCELONA | la Sagrada Família	Hotel	Plaza	Bakery	Historic Site	Beer	Dance Studio	Market	Irish Pub`
* `72	BARCELONA | la Vila Olímpica del Poblenou	Hotel	Nightclub	Lounge	Sport	Plaza	Bakery	Concert Hall	Beach`
* `74	BARCELONA | les Corts	Hotel	Bakery	Sport	Diner	Garden	Transport	Plaza	Art`
* `75	BARCELONA | les Tres Torres	Hotel	Sport	Gourmet Shop	Doctor's Office	Transport	Hot Dog Joint	Multiplex	Bakery`
* `77	MADRID | Embajadores	Hotel	Theater	Art	Plaza	Bookstore	Market	Liquor Store	Sport`
* `78	MADRID | Cortes	Hotel	Art	Plaza	Theater	Jazz Club	Pub	Clothing Store	Market`
* `79	MADRID | Justicia	Hotel	Bakery	Bookstore	Art	Flower Shop	Beer	Plaza	Nightclub`
* `80	MADRID | Universidad	Bookstore	Hotel	Plaza	Art	Theater	Bakery	Miscellaneous Shop	Diner`
* `81	MADRID | Sol	Hotel	Plaza	Art	Gourmet Shop	Cosmetics Shop	Theater	Department Store	Casino`
* `88	MADRID | Atocha	Hotel	Art	Transport	Bakery	Beer	Sport	Concert Hall	Platform`


I know very well Barcelona and I like the above Neighborhoods, so I'd expect the ones from Madrid to be of my liking.

### 2.3 Considerations

More data apart from venues could be considered and surely can be added to the algorithm, so even if this is not yet a refined project the ideas stands and can be used for a larger project, it only needs extra info to be evaluated and eventually added to the neighborhoods.


## 3. Methodology

I first started by tuning the clustering algorithm on a city I know well: Barcelona
This allowed me to understand how the algorithm was close to reality and so possibly so for other cities,
at least in the same Country because there are very similar fundamental characteristics.
So I ran hundreds of times the k-means clustering over Barcelona to find what was the best way to clean-up the venues data and the values for NumberOfVenues and K.
In particular I have found out that the highly differentiated venues categories in Foursquare are not only useless but they introduce noise. So the *first and most important intervention* on the Venues data was to group categories. Foursquare has different categories for example for different cusine, so Spanish Restaurant is different from Italian Restaurant and so on. Since we're not looking for restaurant suggestions I think that what most counts is the total number of restaurants in a neighborhood and not the type of cusine, and this is also valid for example for the different type of Fast Food venues, 'Nachos','Chicken','Hotdog','Hamburger' don't really have any relevant role in characterizing a neighborhood, so they were all grouped into the 'Fast Food' category, similar for Supermarket, minimarket, grocery, those are under 'Supermarket' category, and so on.
*Another very important* decision was based on the characteristics of the specifi cities of Barcelona and Madrid, Supermarket, Bar, Restaurant are by far the most common venues so that removing them is possible to verify the impact of them on the clustering. After many tests I decided to use the algorithm with the aforementioned three categories, this can be changed at any time commenting the instructions in any case.
While using all the categories also the most present seems to flatten a bit the neighborhoods clustering because most of them contain Supermarket, Restaurant, Bar, in the overall it better describes downtown vs periphery.
Finally I used the elbow method to try to find the best K for k-means, a value between 7 and 11 seems to be valid and that matches with my hundreds of tests with manual checking of the goodness of the clustering over the city of Barcelona.
Folium map was used for the visualization.

## 4. Results

### 4.1 Single cities

Checking the clustering at single city level we can see that the location of the neighburhood is characterized by the venues type with a good degree of accuracy, the maps show indeed some colors in central areas and different colors in uptown areas, let's see an example for the city of Madrid:
![Madrid Clustering](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_137.png)

To see the difference with the same clustering but keeping the three categories of 'Restaurant','Supermarket','Bar' we would get this:
![Madrid Clustering](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_140.png)

It's not difficult to see that such categories 'flatten' the results by making neighborhoods much more similar than they are(for example one with more parks might still be clustered in the same as another without parks) but since I tuned the algorithm on a city that I know well, using all the categories better matched the reality (The areas I like or dislike). 

### 4.1 Cross-City Clustering and Neighborhood similarities

The outcome of the final clustering shows a map and a list of cluster labels where neighborhoods from different cities are grouped together.
Altoghoug the algorithm can be improved and the results are possibly not always accurate, it's exciting to have an idea of what neighborhoods could be good to live in or visit based on a starting known city.
 
`55	BARCELONA | la Dreta de l Eixample	Hotel	Restaurant	Supermarket	Bar	Plaza	Bookstore	Sport	Clothing Store	Beauty Salon	Record Shop`
`57	BARCELONA | la Font de la Guatlla	Restaurant	Bar	Supermarket	Sport	Art	Hotel	Plaza	Nightclub	Bookstore	Theater`
`66	BARCELONA | la Salut	Supermarket	Restaurant	Bar	Historic Site	Art	Park	Bakery	Scenic Lookout	Market	Hotel`
`77	MADRID | Embajadores	Restaurant	Bar	Hotel	Supermarket	Theater	Plaza	Bookstore	Art	Market	Park`
`80	MADRID | Universidad	Restaurant	Bar	Supermarket	Bookstore	Hotel	Plaza	Theater	Miscellaneous Shop	Art	Diner`
`81	MADRID | Sol	Restaurant	Hotel	Plaza	Art	Bar	Gourmet Shop	Cosmetics Shop	Theater	Clothing Store	Supermarket`
`83	MADRID | Acacias	Restaurant	Supermarket	Bar	Sport	Art	Theater	Park	Bookstore	Beer	Beauty Salon`
`90	MADRID | Adelfas	Restaurant	Supermarket	Bar	Sport	Transport	Hotel	Beer	Multiplex	Gift Shop	Bakery`
`91	MADRID | Estrella	Bar	Restaurant	Sport	Park	Big Box Store	Pharmacy	Music Venue	Pool	Supermarket	Plaza`
