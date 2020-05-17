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
*Another very important* decision was based on the characteristics of the specifi cities of Barcelona and Madrid, Supermarket, Bar, Restaurant are by far the most common venues so that removing them is possible to verify the impact of them on the clustering. Choosing whether or not to use most common categories should be done based on experience and on Country and this can be changed at any time commenting a few instructions in any case.
While using all the categories also the most present seems to flatten a bit the neighborhoods clustering because most of them contain Supermarket, Restaurant, Bar, in the overall it better describes downtown vs periphery, so it's really a matter of what we want to exalt.
Finally I used the elbow method to try to find the best K for k-means, a value between 7 and 11 seems to be valid and that matches with my hundreds of tests with manual checking of the goodness of the clustering over the city of Barcelona.
Folium map was used for the visualization.

## 4. Results

### 4.1 Single cities

Checking the clustering at single city level we can see that the location of the neighburhood is characterized by the venues type with a good degree of accuracy, the maps show indeed some colors in central areas and different colors in uptown areas, let's see an example for the city of Madrid:
![Madrid Clustering](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_137.png)

To see the difference with the same clustering but keeping the three categories of 'Restaurant','Supermarket','Bar' we would get this:
![Madrid Clustering](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_140.png)

It's not difficult to see that such categories 'flatten' the results by making neighborhoods much more similar than they are because restaurants for example are the prominent venues in most neighborhoods(for example one with more parks might still be clustered in the same as another without parks) so I suggest to tune the algorithm on a city that you know well. Removing or not most present venues categories is one of the main tuning to do, just keep this in mind.

### 4.1 Cross-City Clustering and Neighborhood similarities

The outcome of the final clustering shows a map and a list of cluster labels where neighborhoods from different cities are grouped together.
Altoghough the algorithm can be improved and the results are possibly not always accurate, it's exciting to have an idea of what neighborhoods could be good to live in or visit based on a starting known city.
I have to keep stressing the importance of the tuning of the algorithm on a(or more) well know city.

As pure example we look at the CLUSTER LABEL 3 obtained with K=10, NumTopVenues=10, No categories excluded:

*CLUSTER LABEL: 4*
Neighborhood	1st Venue	2nd Venue	3rd Venue

`5	BARCELONA | Ciutat Meridiana,	Transport,	Plaza,	Pharmacy`

`31	BARCELONA | Vallbona,	Transport,	Sport,	Doctor's Office`

`67	BARCELONA | la Teixonera,	Transport,	Sport,	Stadium`

`124	MADRID | Valverde,	Transport,	Bakery,	Women's Store`

`126	MADRID | El Goloso,	Transport,	Women's Store,	Doctor's Office`

`139	MADRID | Cuatro Vientos,	Transport,	Sport,	Park`

`158	MADRID | Palomeras Sureste,	Transport,	Women's Store,	Doctor's Office`

`164	MADRID | Media Legua,	Transport,	Sport,	Big Box Store`

`182	MADRID | Villaverde,	Transport,	Park,	Electronics Store`

`183	MADRID | San Cristóbal,	Transport,	Sport,	Doctor's Office`

`185	MADRID | Los Rosales,	Transport,	Track Stadium,	Women's Store`

`196	MADRID | Amposta,	Music Venue,	Transport,	Park`


The three Barcelona neighborhoods I know are very peripheric and poor of social venues, I don't like to live there, for example let's have a look at Ciutat Meridiana:
![Barcelona - Ciutat Meridiana](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_149.png)

As you can see it's a remote neighborhood in an area that I would not choose to live in.
I would expect that the ones in Madrid are also similar and not the first choice to enjoy the city.
If we now go and look at CLUSTER LABEL 4 'Barrios' in Madrid we'll find out:

![Madrid Clustering 10/10/NoEx](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_151.png)

Indeed, they are the green dots and they are peripherical.

On the opposite if I look at some neighborhoods I like in Barcelona I'd expect to find in the same cluster label neighborhoods of Madrid that I might like. 

For example looking at the Sagrada Familia neighborhood I like in Barcelona:

`64	BARCELONA | la Sagrada Família	Hotel`
`72	BARCELONA | la Vila Olímpica del Poblenou	Hotel`
`74	BARCELONA | les Corts	Hotel`
`75	BARCELONA | les Tres Torres	Hotel`
`77	MADRID | Embajadores	Hotel`
`78	MADRID | Cortes	Hotel`
`79	MADRID | Justicia	Hotel`
`80	MADRID | Universidad	Bookstore`
`81	MADRID | Sol	Hotel`
`88	MADRID | Atocha	Hotel`

I find that others neighborhoods of Barcelona are possibly similar (and I can confirm for some of them),
and I hope that the MADRID ones can have similar characteristics.

In this graph Sagrada Familia is blue:

![Barcelona Cluster](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_147.png)

Vaguely the 'blue' neighborhoods are more central(keep in mind we're only using venues category for clustering in this proof-of-concept algorithm), let's see if that holds for Madrid too:

![Barcelona Cluster](https://github.com/claudionanni/Coursera_Capstone/blob/master/Selection_148.png)

As we can see it looks like there is some relationship between venues categories and city areas.
I think that once we have proved the idea that we can find some relationship among neighborhoods of different cities using k-means clustering it's really exciting to go and refine the algorithm to be more and more precise.

## 5. Discussion

As a remote worker I've found myself traveling in different cities having no idea on what areas I was going to rent a flat or a room. Usually you spend hours if not days searching for info on the areas of the city as I care to know what kind of area I'm going to stay especially when I don't know the city at all. 
This project is far from a finite product that allows one to find a neighborhood of his liking, 
nevertheless I think the idea is here the important element.
Once the algorithm is refined maybe by adding other datasets along with venues like average house prices it could be a valid enhancement in real estate and renting portals.
As of now I'm not aware of any such portal with this functionality.
Imagine you're searching for a rental flat in a new city, you may add in the filters the names of the neighborhoods of another city you know well(like your hometown) as further filter to be sure you'll like the area.


## 6. Conclusion

I truly believe this project might be of real interest of some house selling/renting portals and even hotel booking companies. Adding this kind of filter could even increase the conversion rate of bookings.
In case anyone is interested and wants to discuss this further is more than welcome to contact me.
