::: {#wrapper}
::: {.flyout-menu .js-flyout-menu}
::: {.flyout-menu__search}
⚲
:::

### Project

[ ]{.js-project-menu}

### General

[ ]{.js-general-menu} [ ]{.js-sidebar .flyout-menu__sidebar}

### Profile

[ ]{.js-profile-menu}
:::

::: {#wrapper2}
::: {#wrapper3}
::: {#top-menu}
::: {#account}
-   [Sign in](/fixit/login){.login}
-   [Standard Sign In](/fixit/login_without_cas){.login-without-cas}
:::

-   [Home](/fixit/){.home}
-   [Projects](/fixit/projects){.projects}
-   [Help](https://www.redmine.org/guide){.help}
:::

::: {#header}
[](#){.mobile-toggle-button .js-flyout-menu-toggle-button}

::: {#quick-search}
[Search](/fixit/projects/isis/search) :
:::

[ ISIS ]{.current-project}
==========================

::: {#main-menu .tabs}
-   [Overview](/fixit/projects/isis){.overview}
-   [Activity](/fixit/projects/isis/activity){.activity}
-   [Roadmap](/fixit/projects/isis/roadmap){.roadmap}
-   [Issues](/fixit/projects/isis/issues){.issues}
-   [News](/fixit/projects/isis/news){.news}
-   [Wiki](/fixit/projects/isis/wiki){.wiki .selected}
-   [Forums](/fixit/projects/isis/boards){.boards}

::: {.tabs-buttons style="display:none;"}
:::
:::
:::

::: {#main}
::: {#sidebar}
### Wiki

-   [Start page](/fixit/projects/isis/wiki)
-   [Index by title](/fixit/projects/isis/wiki/index)
-   [Index by date](/fixit/projects/isis/wiki/date_index)
:::

::: {#content}
::: {.contextual}
:::

[Wiki](/fixit/projects/isis/wiki/Wiki) » [ISIS Online
Workshops](/fixit/projects/isis/wiki/ISIS_Online_Workshops) »

::: {.wiki .wiki-page}
[]{#Camera-Geometry}

Camera Geometry [¶](#Camera-Geometry){.wiki-anchor}
===================================================

------------------------------------------------------------------------

-   [Camera Geometry](#Camera-Geometry)
    -   [Introduction](#Introduction)
    -   [Camera Geometry](#Camera-Geometry-2)
    -   [Camera Information
        Applications](#Camera-Information-Applications)
        -   [Camstats](#Camstats)
        -   [Mosrange](#Mosrange)
        -   [Campt](#Campt)
        -   [Phocube](#Phocube)

[]{#Introduction}

Introduction [¶](#Introduction){.wiki-anchor}
---------------------------------------------

------------------------------------------------------------------------

In order to access and view the geometry for an ISIS3 image cube \[raw
instrument camera cube, (i.e., PDS-EDR)\], the application
[**spiceinit**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/spiceinit/spiceinit.html){.external}
must be **successfully** applied to the cube. Once **spiceinit** has
been applied, there are a number of applications that will be able to
compute and output statistics about your image based on the raw **Camera
Geometry** .

[]{#Camera-Geometry-2}

Camera Geometry [¶](#Camera-Geometry-2){.wiki-anchor}
-----------------------------------------------------

------------------------------------------------------------------------

**Camera Geometry** refers to the viewing geometry of an observation. It
also implies a \'non-projected\' cube (sometimes referred to as a
Level1, though it does not require radiometric calibration). It is
**IMPORTANT** to note that within the ISIS3 environment, unless allowed
to be otherwise specified, **ALL** applications default (for input and
output) to the following geometric reference (regardless of target
body):

-   **Longitude\_Domain = 360** \[Longitudes will be reported in the
    range of 0 to 360 degrees (not -180 to 180)\]
-   **Latitude\_System = Ocentric** \[Versus Ographic; Note: there is
    not difference for a spherical body\]
-   **Longitude Direction = East** \[Longitude values increase to the
    east\]

Definitions for the geometric reference terms can be found in [Learning
About Map Projections](Learning_About_Map_Projections.html){.wiki-page}

[]{#Camera-Information-Applications}

Camera Information Applications [¶](#Camera-Information-Applications){.wiki-anchor}
-----------------------------------------------------------------------------------

------------------------------------------------------------------------

[]{#Camstats}

### **Camstats** [¶](#Camstats){.wiki-anchor}

For a given image cube, the application
[**camstats**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/camstats/camstats.html){.external}
will report Minimum, Maximum, Average and Standard Deviation for the
following:

**Geometric Information**

-   Latitude
-   Longitude
-   Resolution, LineResolution, SampleResolution
-   AspectRatio

**Photometric Information**

-   Phase Angle
-   Emission Angle
-   Incidence Angle
-   LocalSolarTime
-   NorthAzimuth

Example (not all parameters shown):

    camstats from=xxxx.cub linc=1 sinc=1

**NOTE:** The *linc* and *sinc* parameters default to 1. For larger
pixel size images, such as HiRISE or CTX data, setting the *linc* and
*sinc* values to higher values (10, 100) would help the application to
run faster. Set with care knowing that the application is literally
skipping line/sample data to retrieve SPICE information.

-   **camstats** supplies useful information that can be considered and
    applied when map projecting images (Level2 processing).

[]{#Mosrange}

### **Mosrange** [¶](#Mosrange){.wiki-anchor}

Given a list of multiple raw image cubes, the application
[**mosrange**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/mosrange/mosrange.html){.external}
computes the range of latitude/longitude and resolution statistics for
all images given.

Example (not all parameters shown):

    mosrange fromlist=list_of_lev0_w_spice.lis to=output_map_information.map projection=Equirectangular

-   This is one application that allows the user to specify output
    latitude type, longitude direction and longitude domain.

-   Knowing the information about your set of images at this point is
    useful, especially if the goal is to generate a mosaic. The output
    can be used later in defining the desired output map projection in
    Level 2 processing.

[]{#Campt}

### **Campt** [¶](#Campt){.wiki-anchor}

The application
[**campt**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/campt/campt.html){.external}
will supply geometric and photometric information based on a *single*
latitude/longitude value (remember the raw camera geometry defaults when
entering values) or a *single* line/sample coordinate of an image cube.

**Geometric Information**

-   Latitude
-   Longitude
-   Resolution

**Photometric Information**

-   Phase Angle
-   Emission Angle
-   Incidence Angle

**In addition** , this application will return a list of other
spacecraft, sun and instrument related information such as:

-   SpacecraftPosition
-   SpacecraftAzimuth
-   SubSpacecraftLongitude
-   SubSolarLatitude
-   SubSolarLongitude
-   Time information (EphemerisTime, UTC)

Example (not all parameters shown):\
*Enter lat- [](fixit.wr.usgs.gov.html){.wiki-page}* [*Ocentric*
](fixit.wr.usgs.gov.html){.wiki-page} */long-
[](fixit.wr.usgs.gov.html){.wiki-page}* [*360*
](fixit.wr.usgs.gov.html){.wiki-page} *point location*

    campt from=xxxx.cub latitude=0.0 longitude=270.0 type=ground

or

Example (not all parameters shown):\
*Enter line/sample pixel location-current default of application*

    campt from=xxxx.cub line=512 sample=512 type=image

[]{#Phocube}

### **Phocube** [¶](#Phocube){.wiki-anchor}

[**phocube**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/phocube/phocube.html){.external}
will compute and generate a separate output [multi-band ISIS3
cube](Isis_Cube_Format.html){.wiki-page} where each band will represent
the selected (parameter=TRUE) geometric and photometric elements. The
bands are named appropriately in the output cube labels:
**Group=BandBin** .

     Object = IsisCube
         Object = Core
         StartByte   = 65537
         Format      = Tile
         TileSamples = 128
         TileLines   = 128
         Group = Dimensions
           Samples = 1024
           Lines   = 1024
           Bands   = 6
         End_Group
         Group = Pixels
           Type       = Real
           ByteOrder  = Lsb
           Base       = 0.0
           Multiplier = 1.0
         End_Group
       End_Object
        Group = BandBin
        Name = ("Phase Angle", "Emission Angle", "Incidence Angle", "Latitude", "Longitude")
      End_Group

-   **phocube** requires a successful **spiceinit** execution
-   **phocube** can be applied to an unprojected \"Level1\" image cube
    or an individual map projected \"Level2\" image.
-   **phocube** will not work on a mosaic cube, the photometric
    information for each input file is eliminated from the mosaic output
    file.

Example:\
Run **phocube** on a fly-by Cassini ISS-Wide Angle Camera image of
Enceladus. In this example, **phocube** will generate a 6-band output
cube.

-   **NOTE:** The image used in this example has been processed through
    Level1 \[ingestion, spiceinit and radiometric calibration\]. Refer
    to: [Working with Cassini ISS
    Data](Working_with_Cassini_ISS_Data.html){.wiki-page}

Each band will contain the information asked for (parameters set to
true) in the following command:

    phocube from=W1487302209_2.lev1.cub to=W1487302209_2_pho.cub 
            phase=true  emission=true  incidence=true  latitude=true  longitude=true 

-   All bands of the phocube output can be displayed in qview
-   To access a selected band in an application, use the cube-attribute
    syntax.\

For example, calculate and report the average values of the Incidence
Angle (Band 3).\
The command line for the **stats** applications is as follows:

    stats from=W1487302209_2_pho.cub+3  to=W1487302209_2_inc_stats.pvl 

The Example ISS Wide-Angle Camera image of Enceladus and the output of
**phocube** :

![Cassini ISS WA-camera
Enceladus](attachments/download/847/Iss_WAC_enceladus_sm2.png)
[![Iss\_WAC\_ema\_figure.png](attachments/thumbnail/877/300.png)](attachments/download/877/Iss_WAC_ema_figure.png "Phocube-Emission Angle Band)"){.thumbnail}
[![Iss\_WAC\_inc\_figure.png](attachments/thumbnail/878/300.png)](attachments/download/878/Iss_WAC_inc_figure.png "Phocube Incidence Angle Band)"){.thumbnail}

[![Iss\_WAC\_phase\_figure.png](attachments/thumbnail/879/300.png)](attachments/download/879/Iss_WAC_phase_figure.png "Phocube-Phase Angle Band)"){.thumbnail}
[![Iss\_WAC\_lat\_figure.png](attachments/thumbnail/880/300.png)](attachments/download/880/Iss_WAC_lat_figure.png "Phocube-Latitude Band"){.thumbnail}
[![Iss\_WAC\_lon\_figure.png](attachments/thumbnail/881/300.png)](attachments/download/881/Iss_WAC_lon_figure.png "Phocube-Longitude Band)"){.thumbnail}
:::

::: {.attachments}
::: {.contextual}
:::

[Iss\_WAC\_enceladus\_sm2.png](attachments/download/847/Iss_WAC_enceladus_sm2.png){.icon
.icon-attachment}
[View](attachments/download/847/Iss_WAC_enceladus_sm2.png "View"){.icon-only
.icon-magnifier} [ (39.4 KB) ]{.size} [ Kristin Berry, 2016-05-31 12:57
PM ]{.author}

[Iss\_WAC\_ema\_figure.png](attachments/download/877/Iss_WAC_ema_figure.png){.icon
.icon-attachment}
[View](attachments/download/877/Iss_WAC_ema_figure.png "View"){.icon-only
.icon-magnifier} [ (63.6 KB) ]{.size} [ Kristin Berry, 2016-05-31 01:17
PM ]{.author}

[Iss\_WAC\_inc\_figure.png](attachments/download/878/Iss_WAC_inc_figure.png){.icon
.icon-attachment}
[View](attachments/download/878/Iss_WAC_inc_figure.png "View"){.icon-only
.icon-magnifier} [ (61.2 KB) ]{.size} [ Kristin Berry, 2016-05-31 01:17
PM ]{.author}

[Iss\_WAC\_phase\_figure.png](attachments/download/879/Iss_WAC_phase_figure.png){.icon
.icon-attachment}
[View](attachments/download/879/Iss_WAC_phase_figure.png "View"){.icon-only
.icon-magnifier} [ (30.9 KB) ]{.size} [ Kristin Berry, 2016-05-31 01:17
PM ]{.author}

[Iss\_WAC\_lat\_figure.png](attachments/download/880/Iss_WAC_lat_figure.png){.icon
.icon-attachment}
[View](attachments/download/880/Iss_WAC_lat_figure.png "View"){.icon-only
.icon-magnifier} [ (33.6 KB) ]{.size} [ Kristin Berry, 2016-05-31 01:17
PM ]{.author}

[Iss\_WAC\_lon\_figure.png](attachments/download/881/Iss_WAC_lon_figure.png){.icon
.icon-attachment}
[View](attachments/download/881/Iss_WAC_lon_figure.png "View"){.icon-only
.icon-magnifier} [ (43.2 KB) ]{.size} [ Kristin Berry, 2016-05-31 01:17
PM ]{.author}
:::

::: {style="clear:both;"}
:::
:::
:::
:::

::: {#ajax-indicator style="display:none;"}
Loading\...
:::

::: {#ajax-modal style="display:none;"}
:::

::: {#footer}
::: {.bgl}
::: {.bgr}
Powered by [Redmine](https://www.redmine.org/) © 2006-2016 Jean-Philippe
Lang
:::
:::
:::
:::
:::
