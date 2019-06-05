<div id="wrapper">

<div class="flyout-menu js-flyout-menu">

<div class="flyout-menu__search">

⚲

</div>

### Project

<span class="js-project-menu"> </span>

### General

<span class="js-general-menu"> </span>
<span class="js-sidebar flyout-menu__sidebar"> </span>

### Profile

<span class="js-profile-menu"> </span>

</div>

<div id="wrapper2">

<div id="wrapper3">

<div id="top-menu">

<div id="account">

  - [Sign in](login)
  - [Standard Sign In](login_without_cas)

</div>

  - [Home]()
  - [Projects](projects)
  - [Help](https://www.redmine.org/guide)

</div>

<div id="header">

[](#)

<div id="quick-search">

[Search](projects/isis/search) :

</div>

# <span class="current-project"> ISIS </span>

<div id="main-menu" class="tabs">

  - [Overview](projects/isis)
  - [Activity](projects/isis/activity)
  - [Roadmap](projects/isis/roadmap)
  - [Issues](projects/isis/issues)
  - [News](projects/isis/news)
  - [Wiki](projects/isis/wiki)
  - [Forums](projects/isis/boards)

<div class="tabs-buttons" style="display:none;">

</div>

</div>

</div>

<div id="main">

<div id="sidebar">

### Wiki

  - [Start page](projects/isis/wiki)
  - [Index by title](projects/isis/wiki/index)
  - [Index by date](projects/isis/wiki/date_index)

</div>

<div id="content">

<div class="contextual">

</div>

[Wiki](projects/isis/wiki/Wiki) » [ISIS Online
Workshops](projects/isis/wiki/ISIS_Online_Workshops) » [Working with
Cassini VIMS](projects/isis/wiki/Working_with_Cassini_VIMS) »

<div class="wiki wiki-page">

<span id="Level1-VIMS"></span>

# Level1 VIMS [¶](#Level1-VIMS)

-----

  - [Level1 VIMS](#Level1-VIMS)
      - [VIMS Radiometric Calibration](#VIMS-Radiometric-Calibration)
      - [Raw Camera Geometry](#Raw-Camera-Geometry)
      - [Display a VIMS cube](#Display-a-VIMS-cube)
  - [Qview Plot](#Qview-Plot)
      - [Load and display a Multi-Band
        Cube](#Load-and-display-a-Multi-Band-Cube)

<span id="VIMS-Radiometric-Calibration"></span>

## VIMS Radiometric Calibration [¶](#VIMS-Radiometric-Calibration)

-----

  - [**Overview of Radiometric
    Calibration**](Overview_of_Radiometric_Calibration)

The application
[**vimscal**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/vimscal/vimscal.html)
applies the dark current and flatfield correction to the input VIMS
cube. vimscal requires ingestion into ISIS3 (vims2isis) and spiceinit
[(Level 0 processing)](Level0_VIMS)

Notes:

  - By default, the output calibrated image cube will be in [I/F
    Units](Overview_of_Radiometric_Calibration) and
    [32-bit](Understanding_Bit_Types) for precision.

  - All ISIS3 applications default to 'Tile' for output, regardless of
    the input file format

**Example:**

``` 
  vimscal from=v1514302573_1_ir.cub to=C1514302573_1_ir.cub
  vimscal from=v1514302573_1_vis.cub to=C1514302573_1_vis.cub
```

Sample image (v1514302573\_1) is a VIMS observation of Titan
\[Sequence\_Id=S17; Observation\_Id=VIMS\_019TI\_HDAC001\]

IR Portion: Samples=64 x Lines=64 x Bands=256

VIS Portion: Samples=64 x Lines=64 x Bands=96

<span id="Raw-Camera-Geometry"></span>

## Raw Camera Geometry [¶](#Raw-Camera-Geometry)

-----

Camera geometry for a Level 1 VIMS observation can be accessed following
a successful spiceinit (Level 0 Processing).  
See [**Raw Camera Geometry**](Camera_Geometry)

<span id="Display-a-VIMS-cube"></span>

## Display a VIMS cube [¶](#Display-a-VIMS-cube)

-----

<span id="Qview-Plot"></span>

# Qview Plot [¶](#Qview-Plot)

-----

<span id="Load-and-display-a-Multi-Band-Cube"></span>

## Load and display a Multi-Band Cube [¶](#Load-and-display-a-Multi-Band-Cube)

  - Qview will load an entire multi-band cube into memory.  

**Display Single Band in Black and White**

Each Band can be selected to view as follows:

![Qview\_vims\_singleband.png](attachments/download/1033/Qview_vims_singleband.png)

**Display a Red, Green, Blue color composite**

![Qview\_vims\_bandrgb.png](attachments/download/1034/Qview_vims_bandrgb.png)

</div>

<div style="clear:both;">

</div>

</div>

</div>

</div>

<div id="ajax-indicator" style="display:none;">

<span> Loading... </span>

</div>

<div id="ajax-modal" style="display:none;">

</div>

<div id="footer">

<div class="bgl">

<div class="bgr">

Powered by [Redmine](https://www.redmine.org/) © 2006-2016 Jean-Philippe
Lang

</div>

</div>

</div>

</div>

</div>
