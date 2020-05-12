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

## 2.1 Tuning of the algorithm 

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


## 2.2 Example of clustered neighborhoods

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

## 3. Considerations

More data apart from venues could be considered and surely can be added to the algorithm, so even if this is not yet a refined project the ideas stands and can be used for a larger project, it only needs extra info to be evaluated and eventually added to the neighborhoods.

