# IBM - Data Science - Capstone Project
## Project Discussion - May 2020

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

** Tuning of the algorithm **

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



** What data will we use? **

### Neighborhood names

I used the official Spanish Government portal.
For barcelona I use the api directly, for madrid the data is a cumbersome xls file so I downloaded it, cleaned and uploaded to my github.

The data looks like:
``Baró de Viver``
``Bon Pastor``
``Can Baró``
``Can Peguera``
``Canyelles``
``Ciutat Meridiana``
``Diagonal Mar i el Front Marítim del Poblenou``
``Fort Pienc``
``Horta``
``Hostafrancs``
``Les Roquetes``

### Location

geopy geocoder is used for the coordinates

Data looks like:

`	Neighborhood	Latitude	Longitude`
`0	Palacio	       40.415129	-3.715618`
`1	Embajadores	40.409681	-3.701644`
`2	Cortes	       40.414779	-3.697584`
`3	Justicia	40.423957	-3.695747`
`4	Universidad	40.425409	-3.705989`


### Venues info

Foursquare API is used to find the venue around each neighborhood

Then the most frequent venues are found for each neighborhood, data can look like:

`----Antiga Esquerra de l'Eixample----`
         `venue  freq`
`0   Restaurant  0.35`
`1          Bar  0.14`
`2  Supermarket  0.13`
`3        Hotel  0.08`
`4    Fast Food  0.07`


`----Baró de Viver----`
              `venue  freq`
`0        Restaurant  0.27`
`1       Supermarket  0.18`
`2  Toy / Game Store  0.09`
`3         Fast Food  0.09`
`4         Pet Store  0.09`


`----Bon Pastor----`
                           `venue  freq`
`0                     Restaurant  0.50`
`1                    Supermarket  0.17`
`2             Athletics & Sports  0.17`
`3                            Bar  0.17`
`4  Paper / Office Supplies Store  0.00`


`----Camp d'en Grassot----`
         `venue  freq`
`0   Restaurant  0.44`
`1          Bar  0.10`
`2  Supermarket  0.06`
`3       Bakery  0.06`
`4      Theater  0.05`


`----Camp de l'Arpa----`
         `venue  freq`
`0   Restaurant  0.53`
`1    Fast Food  0.11`
`2  Supermarket  0.08`
`3       Bakery  0.08`
`4        Hotel  0.06`




