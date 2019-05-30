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

[Wiki](/fixit/projects/isis/wiki/Wiki) »

::: {.wiki .wiki-page}
[]{#ISIS-Online-Workshops}

ISIS Online Workshops [¶](#ISIS-Online-Workshops){.wiki-anchor}
===============================================================

-   [ISIS Online Workshops](#ISIS-Online-Workshops)
    -   [Welcome to the ISIS Training
        Workshop](#Welcome-to-the-ISIS-Training-Workshop)
    -   [Fundamentals](#Fundamentals)
    -   [General Image Processing](#General-Image-Processing)
    -   [Cartography](#Cartography)
    -   [Advanced](#Advanced)
    -   [Mission Specific ISIS3
        Processing](#Mission-Specific-ISIS3-Processing)
    -   [Programming in ISIS3](#Programming-in-ISIS3)
    -   [Demonstration Material](#Demonstration-Material)

[]{#Welcome-to-the-ISIS-Training-Workshop}

Welcome to the ISIS Training Workshop [¶](#Welcome-to-the-ISIS-Training-Workshop){.wiki-anchor}
-----------------------------------------------------------------------------------------------

The ISIS Training Workshop is a collection of tutorials designed to
enable students to learn the basics and develop progressively advanced
skills in planetary image processing with ISIS3. Many of the tutorials
have interactive exercises where you can visualize what is being
described, and some have links to data you can download and practice
using in ISIS3. Select a lesson below to start learning ISIS.

Notes

-   ISIS3 is scheduled for regular public releases, please be aware that
    some of the contents of this workshop might not be consistent with
    the most recent public release version.\
-   The most obvious inconsistencies would be parameter names and
    parameter defaults.\
-   As resources allow, we will make our best effort to update the
    lessons accordingly, the basics and workflow of the lessons will
    hopefully remain helpful.

[]{#Fundamentals}

Fundamentals [¶](#Fundamentals){.wiki-anchor}
---------------------------------------------

-   [Introduction to ISIS](Introduction_to_ISIS.html){.wiki-page} :
    Basic introduction to ISIS3, its interfaces, display
-   [Locating and Ingesting Image
    Data](Locating_and_Ingesting_Image_Data.html){.wiki-page} : Overview
    of finding image data and importing it into ISIS3
-   [ISIS Cube Format](ISIS_Cube_Format.html){.wiki-page} :
    Understanding the ISIS3 image cube format
-   [Understanding Bit Types](Understanding_Bit_Types.html){.wiki-page}
    : Introduction to image data bit types
-   [Core Base and
    Multiplier](Core_Base_and_Multiplier.html){.wiki-page} :
    Understanding core base and multiplier ISIS3 cube attributes
-   [Special Pixels](Special_Pixels.html){.wiki-page} : Understanding
    what special pixels are and how they are used in ISIS3

[]{#General-Image-Processing}

General Image Processing [¶](#General-Image-Processing){.wiki-anchor}
---------------------------------------------------------------------

-   [The Power of Spatial
    Filters](The_Power_of_Spatial_Filters.html){.wiki-page} :
    Introduction to spatial filters
-   [Removing Striping Noise from Image
    Data](Removing_Striping_Noise_from_Image_Data.html){.wiki-page} :
    General destriping procedure
-   [GeneralUtility- **fx**](General_Utility.html){.wiki-page} : Apply
    arithmetic operations with the
    [fx](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/fx/fx.html){.external}
    application

[]{#Cartography}

Cartography [¶](#Cartography){.wiki-anchor}
-------------------------------------------

-   [SPICE](SPICE.html){.wiki-page} : Spacecraft & Planetary
    ephemerides, Instrument C-matrix and Event kernels
-   [Camera Geometry](Camera_Geometry.html){.wiki-page} : ISIS3
    applications with access to image geometry
-   [Learning About Map
    Projections](Learning_About_Map_Projections.html){.wiki-page} :
    Understanding the types of Projections supported by ISIS3

[]{#Advanced}

Advanced [¶](#Advanced){.wiki-anchor}
-------------------------------------

-   [Image Registration](Image_Registration.html){.wiki-page} : Overview
-   [Automatic Registration](Automatic_Registration.html){.wiki-page} :
    Pattern Matching
-   [Autoseed](Autoseed.html){.wiki-page} : Automatic seeding of
    tiepoints (Updated)
-   [Multi-Instrument
    Registration](Multi-Instrument_Registration.html){.wiki-page} :
    Merging multiple mission data

[]{#Mission-Specific-ISIS3-Processing}

Mission Specific ISIS3 Processing [¶](#Mission-Specific-ISIS3-Processing){.wiki-anchor}
---------------------------------------------------------------------------------------

-   [Mars Reconnaissance Orbiter
    (MRO):](Working_with_Mars_Reconnaissance_Orbiter_(MRO)_Data.html){.wiki-page}
    -   [HiRISE - High Resolution Imaging Science
        Experiment](Working_with_Mars_Reconnaissance_Orbiter_HiRISE_Data.html){.wiki-page}
    -   [CTX (Context
        Camera)](Working_with_Mars_Reconnaissance_Orbiter_CTX_Data.html){.wiki-page}
-   [Mars Global Surveyor
    (MGS):](Mars_Global_Surveyor_Mission.html){.wiki-page}
    -   [MOC (Mars Orbiter
        Camera)](Working_with_Mars_Orbiter_Camera_Data.html){.wiki-page}
-   [Mars Viking Orbiter
    Mission:](Viking_Orbiter_Mission.html){.wiki-page}
    -   [Narrow and Wide Angle
        Camera](Working_with_Mars_Viking_Orbiter_Data.html){.wiki-page}
-   [Cassini-Huygens Mission:](CSS.html){.wiki-page}
    -   [ISS (Imaging Science
        SubSystem)](Working_with_Cassini_ISS_Data.html){.wiki-page}
    -   [RADAR - Imaging, Altimeter, Scatterometer,
        Radiometer](Working_with_Cassini_RADAR.html){.wiki-page}
    -   [VIMS (Visual and Infrared Mapping
        Spectrometer)](Working_with_Cassini_VIMS.html){.wiki-page}
-   Working with Lunar Reconnaissance Orbiter (LRO)
    -   [MiniRF - Miniature Radio Frequency
        instrument](Working_with_Lunar_Reconnaissance_Orbiter_MiniRF_Data.html){.wiki-page}

[]{#Programming-in-ISIS3}

Programming in ISIS3 [¶](#Programming-in-ISIS3){.wiki-anchor}
-------------------------------------------------------------

-   [Exercises 1](Exercises_1.html){.wiki-page} : Basic ISIS3
    programming
-   [Exercises 2](Exercises_2.html){.wiki-page} : Advanced ISIS3
    programming exercises

[]{#Demonstration-Material}

Demonstration Material [¶](#Demonstration-Material){.wiki-anchor}
-----------------------------------------------------------------

-   [Demonstrations of ISIS3 Interactive
    Tools](ISIS_Demo.html){.wiki-page}
-   [Example ISIS Demos](Example_ISIS_Demos.html){.wiki-page}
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
