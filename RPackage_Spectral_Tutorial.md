# A tutorial for the R package : Spectral

This is the documentation for the R package **Spectral** v0.1.

#Introduction to Spectral

**Spectral** is an R package providing a new S4 data type for R that stores spectral, temporal and spatial attributes of measurement data.  Spectral data is usually obtained through radiometric measurements of the electromagnetic energy at various wavelengths. The package also offers methods for accessing and manipulating the spectral (and non-spectral) data. **Spectral** was initially created to answer needs encountered in bio-optical oceanography, remote sensing, environmental and earth sciences. However anyone using spatial/temporal/spectral data of any kind can possibly make use of tools and methods provided by the package. The following S4 classes:

* **_Spectra_** class (stores spatial/temporal/spectral aspects of data)
* **_SpcHeader_** class (stores metadata in an R list object)
* **_SpcList_** class (makes a collection of Spectra objects in an R list)

and basic data access and manipulation methods for :

+ importing 
+ acessing and subsetting
+ converting into R objects
+ analyzing
+ plotting
+ exporting

scientific data are provided. Once spectral data is imported into a *Spectral* object, the  statistical and data processing power of R is available for various kinds of scientific analyses. 

**Spectral** was build on top of another R package called [spacetime](http://cran.r-project.org/web/packages/spacetime/index.html), which, itself, was built on the packages *rgdal* (built on *sp*) and *xts* (built on *zoo*). *rgdal* and *sp* provide spatial attributes and methods. *xts* and *zoo* provide temporal attributes and methods time series analysis methods. *spacetime* facilitates spatio-temporal characterization of data, standardizing the way space and time attributes are stored in the variable. **Spectral** adds the spectral attributes and a simple metadata structure on top of the *STIDF* object provided by *spacetime*.

##Requirements
**Spectral** depends on the R packages *rgdal*, *spacetime* and *xlsx*. You need to install them before you can install **Spectral**. If you don't have them already, try :
```
install.packages(c("rgdal","spacetime","xlsx"),dep=T)
```

##License
The package is issued with a [GPLv3](http://www.gnu.org/copyleft/gpl.html) license. Please consult the license documentation if you would like to use **Spectral** in your software projects.

#Obtaining and installating
The package **Spectral** is maintained and hosted in [Github](https://github.com/PranaGeo/Spectral). There are two ways of getting and setting it up under your R installation :

##Installing from within R
You can first install the **devtools** package using the command :
```
install.packages("devtools")
```

If you have unresolved dependencies to other packages, you can always try to add the parameter `dependencies=TRUE` into `install.packages()`:
```
install.packages("devtools",dependencies=T)
```

Once **devtools** is installed, you can install spectral using the command :
```
require(devtools)
install_github("PranaGeo/Spectral")
```

##Installing from system command line
You can obtain the source code either by cloning the *git* repository from the command line :
```
git clone https://github.com/PranaGeo/Spectral.git
```
or using another (GUI-based) *git* client. Then, in your shell command prompt, try

```
R CMD INSTALL Spectral
```

where *Spectral* is the name of the folder the package source code has been downloaded by git. The above command installs the package for the current user only. If you want to install the package for globally in a multi-user OS, you have to do the installation with super-user privileges. On a debian-based Linux machine, this can be achieved by prepending the command `sudo` into the previous command. For more information on how to install R packages, consult the official [R Installation and Administration](http://cran.r-project.org/doc/manuals/r-release/R-admin.html#Installing-packages) documentation.

#The Spectra class
*Spectra* is the main S4 class provided by the package **Spectral**. It contains slots (members) that store the name of the spectral variable (**\@ShortName** and **\@LongName**), wavelengths of spectral data (**\@Wavelengths**), and units of wavelengths (**\@WavelengthsUnit**), spectral data (**\@Spectra**), non-spectral data (**\@data**), non-spectral data units (**\@Units**) metadata (**\@header**), spatial attributes (**\@sp**), temporal attributes (**\@time** and **\@endtime**) and class version (**\@ClassVersion**).

Let us examine the slots and their respective data types: 

```r
library(Spectral)
```

```
## Loading required package: rgdal
## Loading required package: sp
## rgdal: version: 0.9-1, (SVN revision 518)
## Geospatial Data Abstraction Library extensions to R successfully loaded
## Loaded GDAL runtime: GDAL 1.10.1, released 2013/08/26
## Path to GDAL shared files: /usr/share/gdal/1.10
## Loaded PROJ.4 runtime: Rel. 4.8.0, 6 March 2012, [PJ_VERSION: 480]
## Path to PROJ.4 shared files: (autodetected)
## Loading required package: spacetime
## Loading required package: xlsx
## Loading required package: rJava
## Loading required package: xlsxjars
```

```r
showClass("Spectra")
```

```
## Class "Spectra" [package "Spectral"]
## 
## Slots:
##                                                                       
## Name:        ShortName        LongName     Wavelengths WavelengthsUnit
## Class:       character       character         numeric       character
##                                                                       
## Name:          Spectra          header           Units      InvalidIdx
## Class:          matrix      BiooHeader       character         logical
##                                                                       
## Name:      SelectedIdx    ClassVersion            data              sp
## Class:         logical         numeric      data.frame         Spatial
##                                       
## Name:             time         endTime
## Class:             xts         POSIXct
## 
## Extends: 
## Class "STIDF", directly
## Class "STI", by class "STIDF", distance 2
## Class "ST", by class "STIDF", distance 3
```
If you have a dataset that is non-spectral, you could use the *ST*, *STI* and *STIDF* classses provided by *spacetime* package that provides the slot **\@data**. This slot is optional in **Spectral**, but it makes it possible to work with non-spectral (ancillary) data as well.

#Importing data
This section describes stages of creation of a Spectra object from data located in a csv file. The file is distributed with **Spectral** and contains spectral data, a vertical profile of the particulate absorption coefficient collected at sea at discrete depth in 4 different stations. 

The first step is to create a *data.frame* object using the R function *read.table()*. We have a comma-delimited text file with several measured parameters in columns and observations from different bottles (stations and depths). 


```r
fnm = file.path(base::system.file(package = "Spectral"), "data","particulate_absorption.csv.gz")
abs = read.table(fnm,sep=",",header=T)
abs$STATION=factor(abs$STATION)
abs[1:2,1:17] #Display only the first 2 rows and first 17 columns if the data frame
```

```
##       CRUISE STATION                    TIME CAST METHOD NISKIN REPLICATE
## 1 MALINA2009     394 2009-08-03 22:29:00 UTC   38      N      2         2
## 2 MALINA2009     280 2009-08-04 15:15:00 UTC   40      N      5         2
##        LAT      LONG   PRES        A      Snap    Offset      X300
## 1 69.84703 -133.4959  2.245 12.74161 0.0086613 0.0449174 0.9226343
## 2 70.86902 -130.5137 23.163  1.72918 0.0094426 0.0049271 0.1050914
##        X301      X302      X303
## 1 0.9147542 0.9092862 0.9035436
## 2 0.1030439 0.1020884 0.1009091
```
   
Ancillary (non-spectral) and spectral data are stored in columns 1-13 and 14:514 respectively. Wavelengths are extracted from column names of spectral data. The string variable *Units* stores the units of the spectral variable. The data columns were then arranged so that ancillary data are located at the right of spectral data columns. 


```r
lbd = as.numeric(gsub("X","",colnames(abs)[14:514]))
Units="1/m"
colnames(abs)= gsub("X",paste("anap","_",sep=""), colnames(abs))
colnames(abs)= gsub("PRES","DEPTH", colnames(abs))
abs = abs[,c(14:514,1:13)]
```

Note that we need to rename the depth column (*PRES*) so that it is called *DEPTH*. The *TIME* column needs to be an R *POSIXct* object with the right timezone information. Type `help(POSIXct)` at the R command prompt to get more information about this class.


```r
tz<-strsplit(as.character(abs$TIME)," ")[[1]][[3]] #Extract the timezone
abs$TIME = as.POSIXct(as.character(abs$TIME),tz=tz)
```

The *Spectra* object is created with the constructor function *Spectra()*.

```r
myS<-Spectra(abs,Wavelengths=lbd,Units=Units,ShortName="a_nap")
myS
```

```
## 
##  a_nap  : An object of class "Spectra"
##  501 spectral channels in columns and 26 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  501 channels with units of nm [ 300 , 800 ] -> 300 301 302 303 304 305  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 anap_305 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```
The function Spectra() calls `spacetime::stConstruct()` that creates a `STIDF` object from an input *data.frame* object of long-table format. Type `?spacetime::stConstruct` at the R prompt for more information long and wide tables. *Spectral* accepts the following column names when searching latitude and longitude information : `"Latitude"`, `"LATITUDE"`, `"lat"`, `"LAT"`, `"Longitude",`,`"LONGITUDE"`, `"lon"`, `"LON"`,`"long"`, `"LONG"`. If no suitable column is found, *LAT* and *LONG* takes the artificial value of 1. As mentioned above, Time needs to be stored in column `"TIME"`. If no such a column is found, an artificial vector sequence was created from 1 to the number of rows.  According to the way spacetime is built,  if the measurements have been performed over a time interval (instead of instantaneous measurements), the length of intervals can be specified in the column `"ENDTIME"`. If no such column is found, the data is assumed to be acquired in a time instance (`ENDTIME=TIME`).

Ancillary data is stored in the slot **\@data** while the spectral data, in slot **\@Spectra**. A spectra object could also be created with or without ancillary data. Since we will later need Ancillary data, it is best to conserve it in the case of this example. 

It is possible to inquire about the Spectra object using utility functions `dim()`, `ncol()`, `nrow()`, `names()` and `spc.colnames()`. The latter function returns the column names of spectral data, omitting those of ancillary data.

```r
dim(myS) 
```

```
## [1]  26 501
```

```r
ncol(myS) 
```

```
## [1] 501
```

```r
nrow(myS) 
```

```
## [1] 26
```

```r
tail(names(myS))
```

```
## [1] "NISKIN"    "REPLICATE" "DEPTH"     "A"         "Snap"      "Offset"
```

```r
tail(spc.colnames(myS))
```

```
## [1] "anap_795" "anap_796" "anap_797" "anap_798" "anap_799" "anap_800"
```

#Accessing data
##Getting and setting data slots

To extract (get) and to change (set) wavelengths:

```r
head(spc.getwavelengths(myS))
```

```
## [1] 300 301 302 303 304 305
```

```r
spc.setwavelengths(myS) <- 300:800 
```

##Subsetting
Subsetting with row indexes using the “[“ operator returns a Spectra object. The following command extracts rows 1 to 10 and spectral columns 30 to 50 (provided in integer format). Ancillary data is unchanged. 

```r
myS[1:10]
```

```
## 
##  a_nap  : An object of class "Spectra"
##  501 spectral channels in columns and 10 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  501 channels with units of nm [ 300 , 800 ] -> 300 301 302 303 304 305  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 anap_305 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

The “[“ operator also supports column names :

```r
myS[,"anap_400"] 
```

```
## 
##  a_nap  : An object of class "Spectra"
##  1 spectral channel in columns and 26 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  1 channel with units of nm [ 400 , 400 ] -> 400  ...
##  Spectra Columns:  anap_400 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

```r
myS[,c("anap_400","anap_500")] 
```

```
## 
##  a_nap  : An object of class "Spectra"
##  2 spectral channels in columns and 26 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  2 channels with units of nm [ 400 , 500 ] -> 400 500  ...
##  Spectra Columns:  anap_400 anap_500 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

If only a set of wavelengths are desired, either the column indexes have to be proveded in integer format or the desired wavelengths have to be provided in numeric (floating) format :


```r
myS[1:10,30:50] #Selection of channels by column index
```

```
## 
##  a_nap  : An object of class "Spectra"
##  21 spectral channels in columns and 10 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  21 channels with units of nm [ 329 , 349 ] -> 329 330 331 332 333 334  ...
##  Spectra Columns:  anap_329 anap_330 anap_331 anap_332 anap_333 anap_334 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

```r
lbd = as.numeric(c(412,440,490,555,670))
myS[1:10,lbd] #Selection of channels by wavelength
```

```
## 
##  a_nap  : An object of class "Spectra"
##  5 spectral channels in columns and 10 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  5 channels with units of nm [ 412 , 670 ] -> 412 440 490 555 670  ...
##  Spectra Columns:  anap_412 anap_440 anap_490 anap_555 anap_670 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

A subset of the spectra can also be extracted over a range of wavelengths using the following formulation :

```r
myS[1:10,"415::450"] 
```

```
## 
##  a_nap  : An object of class "Spectra"
##  36 spectral channels in columns and 10 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  36 channels with units of nm [ 415 , 450 ] -> 415 416 417 418 419 420  ...
##  Spectra Columns:  anap_415 anap_416 anap_417 anap_418 anap_419 anap_420 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

If numeric values are required instead of a *Spectra* object, use the “$" or the “[[" operators

```r
myS$CAST #Returns Ancillary data
```

```
##  [1] 38 40 40 41 41 41 41 41 44 44 44 44 44 44 51 51 51 51 51 51 51 51 51
## [24] 51 52 52
```

```r
myS$anap_400 #Returns spectra as numeric vector
```

```
##  [1] 0.4345009 0.0472191 0.0431448 0.0334085 0.0366025 0.0453854 0.0513998
##  [8] 0.1312243 0.0618284 0.1265693 0.1137473 0.0079286 0.0355068 0.0114464
## [15] 0.0114911 0.0086473 0.0060563 0.0034033 0.0047790 0.0049624 0.0069034
## [22] 0.0051754 0.0037742 0.0014785 0.0078290 0.0105174
```

```r
head(myS[["anap_400"]]) #Returns spectra as numeric vector
```

```
## [1] 0.4345009 0.0472191 0.0431448 0.0334085 0.0366025 0.0453854
```

```r
head(myS[[c("Snap","Offset")]]) #Returns data.frame
```

```
##        Snap    Offset
## 1 0.0086613 0.0449174
## 2 0.0094426 0.0049271
## 3 0.0082714 0.0054899
## 4 0.0089460 0.0050306
## 5 0.0085369 0.0046916
## 6 0.0084656 0.0050392
```

Subsetting can also be achieved using the implementation of the R function subset() for *Spectra* and *SpcList* classes. It is possible to perform a row-wise selection 

```r
subset(myS,DEPTH<=30) #Subsetting rows with respect to the value of Ancillary data
```

```
## 
##  a_nap  : An object of class "Spectra"
##  501 spectral channels in columns and 15 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  501 channels with units of nm [ 300 , 800 ] -> 300 301 302 303 304 305  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 anap_305 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

```r
subset(myS,DEPTH<=30)$DEPTH
```

```
##  [1]  2.245 23.163  2.149 25.965 16.889 10.741  4.878  2.297 18.826  2.078
## [11] 29.090 18.758  8.762  2.015  1.956
```

```r
subset(myS,anap_440<=0.01) #Subsetting rows with respect to the value of Spectral data
```

```
## 
##  a_nap  : An object of class "Spectra"
##  501 spectral channels in columns and 14 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  501 channels with units of nm [ 300 , 800 ] -> 300 301 302 303 304 305  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 anap_305 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 71.266588 72.05774 ) LAT( -130.89655 -130.60843 )
##  Time : periodicity of 0 secs between (2009-08-04 22:07:00 - 2009-08-05 16:23:00), tz=UTC
```

```r
subset(myS,subset=DEPTH<=30,select="CAST") #Selecting Ancillary data columns, leaving Spectral columns intact
```

```
## 
##  a_nap  : An object of class "Spectra"
##  501 spectral channels in columns and 15 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  501 channels with units of nm [ 300 , 800 ] -> 300 301 302 303 304 305  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 anap_305 ...
##  Ancillary Columns:  CAST ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

```r
subset(myS,subset=DEPTH<=30,select="anap_440") #Selecting Spectral data columns, leaving Ancillary columns intact
```

```
## 
##  a_nap  : An object of class "Spectra"
##  1 spectral channel in columns and 15 observations in rows 
##  LongName:  spvar2 longname 	 Units:  1/m 
##  Wavelengths :  1 channel with units of nm [ 440 , 440 ] -> 440  ...
##  Spectra Columns:  anap_440 ...
##  Ancillary Columns:  idx CRUISE STATION CAST METHOD NISKIN ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

To see the implementation of subset() for the *Spectra* class, try :

```r
showMethods(subset,classes="Spectra",includeDefs=T) 
```

##Selecting and flagging rows as invalid
It is possible to select some of the rows manually or with the help of the mouse. As of the writing of this document, only records (rows) of a Spectra object can be selected with mouse. To manually set the first five observations as selected, use :

```r
idx=rep(FALSE,nrow(myS)); 
idx[1:5]=TRUE
spc.setselected.idx(myS)<-idx 
```

Set the selected spectra as Invalid :

```r
spc.setinvalid.idx(myS)<-spc.getselected.idx(myS) 
```

The function spc.select() needs the Spectra plot created by the spc.plot() method. First call spc.plot(), then use the left button of the mouse to select spectra. To end the selection process, click on an empty area or push the right mouse button : Row indexes of selected curves will display in the R command line. The function `spc.setselected.idx()` stores the indexes in the slot **SelectedIdx** of the variable.


```r
spc.plot(myS)
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-17-1.png) 

```r
spc.setselected.idx(myS)<-spc.select(myS)
```

```r
spc.getselected.idx(myS)
```

```
##  [1]  TRUE  TRUE  TRUE  TRUE  TRUE FALSE FALSE FALSE FALSE FALSE FALSE
## [12] FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE FALSE
## [23] FALSE FALSE FALSE FALSE
```

The display of selected and invalid rows is currently not implemented in plotting functions (ex. spc.plot(), spc.plot.depth(), spc.plot.time()). The slot **SelectedIdx** will be reset if the dimensions of the *Spectra* object is changed by subsetting or another operation.

#Data conversion
##Converting to/from different R data types
###Converting from data.frame
A data.frame can be directly converted to a *Spectra* object using the as() function if the **ShortName**, **LongName** (optional), **Wavelengths** and **Units** are present as *data.frame attributes* and if there is a column called **TIME** containing a time-based (see `xts::is.timeBased()` data. The columns  of the data.frame need to be rearranged before the conversion so that numeric columns bearing spectral data come first :


```r
#Set the attributes
attr(abs,"ShortName")="anap"
attr(abs,"LongName")="Non-algal particulate absorption"
attr(abs,"Wavelengths")=lbd
attr(abs,"Units")=Units 
class(myS<-as(abs,"Spectra"))
```

```
## [1] "Spectra"
## attr(,"package")
## [1] "Spectral"
```

The attribute “LongName" is optional. If not provided, the constructor function *Spectra* will assume `LongName="spvar longname"` while the conversion function takes **ShortName** as **LongName**.

###Converting to data frame
Converting the Spectra object back to data.frame

```r
class(as(myS,"data.frame"))
```

```
## [1] "data.frame"
```

###Converting to STIDF
Converting the Spectra object to *STIDF* class of package *spacetime*. Note that both the ancillary and spectral data is preserved but all spectral attributes (units, wavelengths, short name, long name etc.) are lost after such a conversion.


```r
class(as(myS,"STIDF"))
```

```
## [1] "STIDF"
## attr(,"package")
## [1] "spacetime"
```

###Converting from STIDF
See the example using the constructor function `Spectral::Spectra()` given in section [ *Importing data*](#importing-data).

###Creating a SpcList
Creating a SpcList object from a list of Spectra objects. The two following lines produces the same result

```r
BL = SpcList(list(myS,myS))
BL = as(list(myS,myS),"SpcList")
```

A more useful application would be through the use of the function spc.makeSpcList(). This function constructs a SpcList object from a Spectra object using an ancillary data column that is of type factor. In the following example, we separate the Spectra object myS (containing rows from 4 stations) into several Spectra objects, each of which containing rows from the same station.


```r
myS$STATION 
```

```
##  [1] 394 280 280 280 280 280 280 280 260 260 260 260 260 260 220 220 220
## [18] 220 220 220 220 220 220 220 220 220
## Levels: 220 260 280 394
```

```r
BL = spc.makeSpcList(myS,"STATION")
```

The function `spc.data2header()` can be used to populate the header of each element of BL with the value of the column STATION. Since we are certain that all the STATION columns of all individuals elements of BL are the same, we can compress the column (taking only the first element from data column into the header.


```r
BL=spc.data2header(BL,headerfield="Station",dataname="STATION", compress=T)  
spc.getheader(BL,"Station")
```

```
## [1] 394 280 260 220
## Levels: 220 260 280 394
```

Set the by slot of SpcList so that elements of it are distinguished from one another using the Station header value. This is also useful when plotting several items of a *SpcList* together. See the section on [plotting *Spectra* objects](#plotting).


```r
BL@by="Station"
BL
```

```
## Station 394 :
##  anap  : An object of class "Spectra"
##  5 spectral channels in columns and 1 observations in rows 
##  LongName:  Non-algal particulate absorption 	 Units:  1/m 
##  Wavelengths :  5 channels with units of nm [ 412 , 670 ] -> 412 440 490 555 670  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 ...
##  Ancillary Columns:  anap_305 anap_306 anap_307 anap_308 anap_309 anap_310 ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC 
## Station 280 :
##  anap  : An object of class "Spectra"
##  5 spectral channels in columns and 7 observations in rows 
##  LongName:  Non-algal particulate absorption 	 Units:  1/m 
##  Wavelengths :  5 channels with units of nm [ 412 , 670 ] -> 412 440 490 555 670  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 ...
##  Ancillary Columns:  anap_305 anap_306 anap_307 anap_308 anap_309 anap_310 ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC 
## Station 260 :
##  anap  : An object of class "Spectra"
##  5 spectral channels in columns and 6 observations in rows 
##  LongName:  Non-algal particulate absorption 	 Units:  1/m 
##  Wavelengths :  5 channels with units of nm [ 412 , 670 ] -> 412 440 490 555 670  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 ...
##  Ancillary Columns:  anap_305 anap_306 anap_307 anap_308 anap_309 anap_310 ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC 
## Station 220 :
##  anap  : An object of class "Spectra"
##  5 spectral channels in columns and 12 observations in rows 
##  LongName:  Non-algal particulate absorption 	 Units:  1/m 
##  Wavelengths :  5 channels with units of nm [ 412 , 670 ] -> 412 440 490 555 670  ...
##  Spectra Columns:  anap_300 anap_301 anap_302 anap_303 anap_304 ...
##  Ancillary Columns:  anap_305 anap_306 anap_307 anap_308 anap_309 anap_310 ...
##  Bounding box: LON( 69.847033 72.05774 ) LAT( -133.4959 -130.5083 )
##  Time : periodicity of 0 secs between (2009-08-03 22:29:00 - 2009-08-05 16:23:00), tz=UTC
```

##Converting to/from different file formats
###Exporting into text format
It is possible to save the spectra object on disk using `spc.export.text()`.


```r
spc.export.text(myS,filename="anap.txt")
```

```
## [1] "Wrote anap.txt"
```

The resulting text file has a special arrangement in a text file and can easily be read in a spreadsheet program like LibreOffice or Excel. It contains the header information in lines that start with *Spectra|header*. Informations relevant to the spectral object slots start with *Spectra|*. These two tokens are followed by the name of the field that is being described and its value, separated by ";". Multiple values are supported. Text files that were saved with `spc.export.text()` or arranged in this format by other means can be imported back into R with `spc.import.text()`, resulting in a *Spectra* object :


```r
class(myS<-spc.import.text("anap.txt"))
```

```
## [1] "Spectra"
## attr(,"package")
## [1] "Spectral"
```
###Exporting into spreadsheet format
It is also possible to export a spectra object into Excel's *.xlsx* format using the R package *xlsx*. The resulting file contains only one sheet and the name of the sheet is taken from the value of the slot *ShortName* :  


```r
#spc.export.xlsx(myS,filename="anap.xlsx") #Gives an error in RStudio
```
###Exporting into various spatial formats
It is very easy to export data stored in a *Spectra* object compatible with a GIS or web mapping application, thanks to its architecture that relies on packages **sp** and **rgdal**. If only the spatial features are to be exported, just extract the **\@sp** slot of the *Spectra* object and feed it to `rgdal::writeOGR()` to save it on disk in a vector format supported by **rgdal**. If the data are also to be included, combine spectral and/or non-spectral in one *data.frame* object and  combine them under one of the *sp* object that represent data in a data.frame object (*SpatialPixelsDataFrame*, 	*SpatialPixelsDataFrame*, *SpatialPointsDataFrame*, *SpatialPointsDataFrame*, *SpatialLinesDataFrame* or *SpatialPolygonsDataFrame*) before feeding it into `rgdal::writeOGR()`. 

```
example here
```

Try `rgdal::ogrDrivers()` to inquire which spatial vector formats are supported in your installation of **rgdal**. For more information on how to export an **sp** object, consult **rgdal** documentation with `?rgdal::writeOGR` as its syntax largely depends on the export format. 

Please note that saving spectral data into an vector format supported by *OGR* will probably result in the loss of the spectral attributes. It is of course possible to manually pack wavelength and other spectral attributes along with data or inside metadata. However, to our knowledge, as of writing of this text, there is still no well-known vector spatial format that expresses spectral attributes of data in a convenient, consistent and standard fashion. This is also partly why the package **Spectral** was developed.

#Plotting
To plot a Spectra object using the base R graphics, use spc.plot(). This method uses the R function matplot(). If there are too many observations (rows), plotting with matplot() can be very slow and may result in a  figure cluttered with too many curves. To avoid such a disturbance such a case, use the argument maxSp. The following command will graph four spectra only, distributed evenly between the first and the last rows :



```r
par(mfrow=c(1,2))
spc.plot(myS)
spc.plot(myS,maxSp=4) 
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-30-1.png) 

```r
par(mfrow=c(1,1))
```

Plotting the Spectra object with respect to depth can be achieved by spc.plot.depth() :


```r
par(mfrow=c(1,3))
spc.plot.depth(myS, "anap_300") 
spc.plot.depth(myS, c("anap_300","anap_500")) 
spc.plot.depth(myS, c("anap_300", "Snap"))
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-31-1.png) 

```r
par(mfrow=c(1,1))
```

Plotting a Spectra object with respect to observation number (channels with respect to row index) : 


```r
spc.plot.time(myS)
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-32-1.png) 

The previous command draws a maximum number of 50 channels (default maxSp=50) among all spectral data. It is also possible to draw only 7 spectra.


```r
spc.plot.time(myS, maxSp=7) 
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-33-1.png) 

A SpcList object containing several Spectra objects can be graphed in the same page in a grid structure. The function spc.plot.grid() calls spc.plot() for every grid element. The grid panels are named according to the Station header value.

```r
spc.plot.grid(BL,"spc.plot", nnrow=2, nncol=2)
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-34-1.png) 

It is also possible to draw a grid of depth profiles if the dataset contains a column called *DEPTH*. The following command will plot depth profiles of 10 columns evenly distributed between the first and last columns. If  the function matches columns that have different units, a new x-axis will be drawn at the top for the additional unit. Only two units will are supported at this moment.


```r
#spc.plot.grid(BL,"spc.plot.depth", nnrow=2, nncol=2)
```

Additional arguments that can be used to format regular plotting functions of R can also be passed :
```
spc.plot.grid(BL,"spc.plot.depth", nnrow=2, nncol=2,ylim=c(60,0)) 
```

The function spc.plot.grid() will draw only a number of maxSp columns by default. It is possible to change this behavior by setting the input argument maxSp.


```r
#spc.plot.grid(BL,"spc.plot.depth", nnrow=2, nncol=2, maxSp=5)
```

To plot only one column per panel, make sure the name (or the column index) of the variable is passed to spc.plot.depth() through spc.plot.grid().

```r
#spc.plot.grid(BL,"spc.plot.depth", X="anap_300",nnrow=2, nncol=2)
```

It is also possible to draw various SpcLists objects on the same graph. Overlay of Spectra can be achieved using spc.plot.overlay()


```r
spc.plot.overlay(BL,lw=2)
```

![](RPackage_Spectral_Tutorial_files/figure-html/unnamed-chunk-38-1.png) 

#More information
The documentation of individual functions is not complete yet. To inquire about all the input arguments of a method, use the function showMethods()


```r
showMethods("spc.plot.overlay",includeDefs=T) 
```
#TO BE DONE
**Spectral** is an open-source project. Contributions are welcome for the tasks in our to-do list:

* documenting the functions
* better (interactive) plotting and mapping functions (ggplot, ggmap, Rmaps etc)

Please contact the author sa.cizmeli@usherbrooke.ca if you would like to contribute to the project.
