The plate boundaries of model NUVEL-1A [DeMets et al., 1990], the hotspot locations [Muller et al., 1993] and a catalogue of earthquakes can be added. The catalogue of earthquakes is not exhaustive, it has been built with a minimum of earthquakes such that plate boundaries can be seen. We used events deeper than 100 km depth with magnitudes greater than 5.9 in the time range 1976-1998 and we added all events with magnitudes greater than 5.0 in the time range 2010-2011. Magnitudes were chosen to be larger than 5.0 to keep the dataset small.

However, the user may want to change for another plate boundary model, or hotspot and earyhquake catalogue. To that aim he can provide his own files with the same format as those already provided with the same name.

***

## **Plate boundary model**

The file must be named plate_boundaries.xy and contains in the first column the longitude and in the second column the latitude. Every segment of boundary should be separated by NaN values as illustrated below.

`...`   
`10.30000 -53.2000`  
`11.5000 -53.0000`  
`13.0000 -52.7000`  
`14.2000 -52.4000`  
`15.0000 -52.2000`   
`15.4000 -51.9000`  
`NaN NaN`  
`15.3000 -51.9000`  
`16.1000 -51.9000`  
`16.4000 -52.1000`  
`17.3000 -52.4000`  
`...`  

***

##  **Hotspot catalogue**

The file must be named points_chauds.xy and contains in the rst column the longitude of the hotspots and in the second column the latitude of teh hotspots (see below).

`...`  
`42.0000 12.0000`  
`-25.0000 -17.0000`  
`-14.3700 -7.9500`  
`-139.9699 -29.3722`  
`-28.0000 38.0000`  
`-113.0000 27.0000`  
`164.7017 -67.3982`  
`...`  

***

## **Earthquake catalogue**

The file must be named catalogue.xy and contains in the first column the longitude of the event, in the second column the latitude of the vent and in the third column the depth of the event (see below).

`...`  
`167.81 -15.97 174`  
`120.07 -7.37 623`  
`166.95 -14.91 103`  
`129.74 -6.90 186`  
`-177.61 -19.46 453`  
`70.64 36.33 196`  
`-68.51 -20.54 134`  
`...`  