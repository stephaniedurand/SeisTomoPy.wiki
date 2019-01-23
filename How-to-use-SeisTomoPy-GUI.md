It is possible to use SeisTomoPy tools via the GUI graphical interface. To do so you have to launch the GUI interface. Thanks to the top bar you can navigate through the differents tools. For each of them you can save the plots as well as some useful output files. First run:

`ipython -m SeisTomoPy.gui`  

***

## **Cross sections**

Go on the tab Cross section. You get on a screen with a map at the bottom and an empty space at the top. The empty space is where the cross section is going to be plotted. The parameters are already set to default values so that you can already click on the button PLOTTING (top right button). After some seconds, the cross section will appear. You can then start to play with the tool. First you can change the location of the profile. To do so:  

1. Clik on the map at the bottom which will move the profile. What you set is the mid-point of the profile (yellow dot). You can also manually enter the values of the latitude and longitude of the mid-point you desire.  
2.  Change the azimuth of the profile. Then you can change some parameters:  
3.  The width of the profile.  
4.  The maximum depth down to which the cross section will be plotted.  
5.  The tomographic model and parameter to be plotted.  
6.  The spherical harmonic degree up to which the model will be plotted. It can be at most 60.  
7.   The maximum values of the velocity perturbations used for the colorbar.  

All these actions are summarized on Figure bwlow.  

You can save the plots clicking on SAVE FIGURE (top right button). Then you will be asked to choose a location. This will produce two pdf files:  
*  map_MODEL_PARA_LAT_LON_AZI.pdf  
*  crossec_MODEL_PARA_LAT_LON_AZI.pdf  
MODEL, PARA, LAT, LON and AZI correspond respectively to the tomographic model, the parameter, the latitutde and longitude of the mid-point and the azimuth used for generating the profile.  

You can also save some useful output files by clicking on SAVE OUTPUT. A folder entitled output_crossection_LAT_LON_AZI will appear at the desire location. It contains 3 files:
*  output_cross_MODEL.out: file containing all the values to reproduce the cross section. There are 6 columns: latitude, longitude, radius (km), dln(Vp) (%), dln(Vs) (%), dln(rho) (%).
*  MODEL_input_AxiSEM.sph: input file for running synthetic seismograms with AxiSEM. It is important to note that these files give the velocity perturbations with respect to the reference model used in every tomographic inversion so that if the user provides this file to AxiSEM he should also provide the good reference model file. They are provided in Taup_models/AXISEM_REF.    
* MODEL_PathPy.sph: file that can be used in PathPy (see later).

![Cross section](https://github.com/stephaniedurand/SeisTomoPy/blob/master/Documentation/SeisTomoPy_notebook/figures/crosspy.png)

***

## **Maps**

Now go to the tab Maps. You get on a screen with an empty space which is where the map is going to be plotted. The parameters are already set to default values so that you can already click on the button PLOTTING (top right button). After some seconds, the map will appear. Then you can change some parameters:
1.  The depth of the map.
2.  The tomographic model and parameter to be plotted.
3.  The spherical harmonic degree up to which the model will be plotted. It can be at most 60.
4.  The maximum values of the velocity perturbations used for the colorbar.

All these actions are summarized on Figure below.

You can save the plot by clicking on SAVE FIGURE (top right button). This will produce one pdf file:
*  map_MODEL_PARA_DEPTH.pdf  
MODEL, PARA and DEPTH correspond respectively to the tomographic model, the parameter and the depth used for generating the map.

You can also save some useful output files by clicking on SAVE OUTPUT. A folder entitled output_map_DEPTH will appear at the desire location. It contains 4 files:
 * 3 files map_NEW_MODEL_PARA.out: les containing all the values to reproduce the map. There are 3 columns: latitude, longitude, dln(PARA) (%).
*  output_map_MODEL.out: summuray le with 5 columns: latitude, longitude, dln(Vp) (%), dln(Vs) (%), dln(rho) (%).

![Map](https://github.com/stephaniedurand/SeisTomoPy/blob/master/Documentation/SeisTomoPy_notebook/figures/mappy.png)

***

## **Spectrum**

Now go to the tab Spectrum. You get on a screen with an empty space that is where the spectrum will be plotted. The parameters are already set to default values so that you can already click on the button PLOTTING (top right button). After some seconds, the spectrum will appear. Then you can change some parameters:
The tomographic models to be used.
1.  The depth at wich the spectrum is being computed.
2.  The parameter.
3.  The spherical harmonic degree up to which the spectrum will be computed. It can be at most 40.
4.  It is also possible with this tool to compute the spectrum of any other model that the user perhaps have. Then the user must load the file with the model at a given depth for a given parameter using the space entitle \Select a le" by clicking on the button \load". The file must have a precise format. Please refer to section input files to have details about these files.

All these actions are summarized on Figure below.

You can save the plot by clicking on SAVE FIGURE (top right button). This will produce one pdf file:
*  spectre_DEPTH.pdf
DEPTH correspond the depth at which the spectrum has been computed.

You can also save some useful output files by clicking on SAVE OUTPUT. A folder entitled output_spectre_DEPTH will appear at the desire location. It contains as many files as the number of tomographic models used:
*  spectre_MODEL_PARA_DEPTH.out: file containing all the values of the spectrum. There are 2 columns: harmonic degree, spectrum.

![Spectrum](https://github.com/stephaniedurand/SeisTomoPy_V3/blob/master/Documentation/SeisTomoPy_notebook/figures/specpy.png)
[Spectrum](https://github.com/stephaniedurand/SeisTomoPy_V3/blob/master/Documentation/SeisTomoPy_notebook/figures/specpy.png)

***

## **Correlation**

Now go to the tab Correlation. You get on a screen with an empty space that is where the correlation will be plotted. The parameters are already set to default values so that you can already click on the button PLOTTING (top right button). After some seconds, the spectrum will appear. Then you can change some parameters:
 1. The two tomographic models.
2.  The two depths.
3.  The two parameters.
4.  The spherical harmonic degree up to which the spectrum will be computed. It can be at most 40.
5.  It is also possible with this tool to compute the correlation with any other model that the user perhaps have. Then the user must load the file with the model at a given depth for a given parameter using the space entitled \Select a file" by clicking on the button \load". The file must have a precise format. Please refer to section input file to have details about these files. Be careful, if this option is to be used, then the tomographic model shouldbe set to \None".

All these actions are summarized on Figure below.

You can save the plot by clicking on SAVE FIGURE (top right button). Then you will be ask to choose a location. This will produce one pdf file:
*  correlation.pdf

You can also save some useful output files by clicking on SAVE OUTPUT. A folder entitled output\_corr will appear at the desire location. It contains 1 file:
*  corr_MODEL1_MODEL2.out: file containing all the values of the correlation. There are 2 columns: harmonic degree, correlation.

[Correlation](https://github.com/stephaniedurand/SeisTomoPy_V3/blob/master/Documentation/SeisTomoPy_notebook/figures/corrpy.png)

***

## **Paths**

Now go to the tab Path. You get on a screen with an empty space that is where the paths will be plotted.
1. The first thing to do with Path is to load a cross section. This can be achieved by clicking on \load cross-section" and first using the file generated by Cross section tool (MODEL_PathPy.sph).
2.  Then in order to properly read this file the user must give the starting and ending depths in the file, as well as the depth step. Idem for the width of the cross section. It is then already possible to test if the file is properly read by clicking on PLOTTING, and the cross section should appear.

[Path1](https://github.com/stephaniedurand/SeisTomoPy_V3/blob/master/Documentation/SeisTomoPy_notebook/figures/pathpy1.png)

3.  Then you may want to plot on top of the tomographic model some seismic wave paths. To do so you have to load earthquake and station files and give a list of seismic phases. For the earthquake and station files, they must contain two columns with the angle (in degrees) and the depth (in km) of the earthquakes and stations. Examples of these files are event.xy and station.xy.
4.   Finally, you have to give a liste of seismic phases. It is finally possible run the calculations by clicking on PLOTTING, and the cross section with the paths should appear.

The plot can be saved by clicking on SAVE FIGURE and a path.pdf file will appear at the chosen location.

[Path2](https://github.com/stephaniedurand/SeisTomoPy_V3/blob/master/Documentation/SeisTomoPy_notebook/figures/pathpy2.png)

***

## **Travel times**

The last tool is Travel time. For this tool you need first
 1. to load a file with the earthquake and station locations. This file contains 5 columns with event latitude, event longitude, event depth, station latitude and station longitude.
2.  Then the user must precise the seismic waves to be computed.
3.  And finally a tomographic model must be chosen. The travel time will be computed by clicking on CALCULATE. The summary of the calculation will appear in the empty space on the right.

The travel times can be saved by clicking on SAVE OUTPUT which will create a folder travel times output.

[Time](https://github.com/stephaniedurand/SeisTomoPy_V3/blob/master/Documentation/SeisTomoPy_notebook/figures/timepy.png)