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
Workshops](projects/isis/wiki/ISIS_Online_Workshops) »

<div class="wiki wiki-page">

<span id="Special-Pixels"></span>

# Special Pixels [¶](#Special-Pixels)

-----

  - [Special Pixels](#Special-Pixels)
      - [Introduction to Special
        Pixels](#Introduction-to-Special-Pixels)
          - [What are special pixels?](#What-are-special-pixels)
          - [How are special pixels set?](#How-are-special-pixels-set)
      - [Special Pixels in ISIS3](#Special-Pixels-in-ISIS3)
          - [How many special pixel values exist in
            ISIS3?](#How-many-special-pixel-values-exist-in-ISIS3)
          - [Are the special pixel values propagated between different
            bit
            types?](#Are-the-special-pixel-values-propagated-between-different-bit-types)
          - [Is the NULL special pixel defined as 0 for all bit
            types?](#Is-the-NULL-special-pixel-defined-as-0-for-all-bit-types)
      - [Interactive Special Pixel
        Demonstration](#Interactive-Special-Pixel-Demonstration)
      - [Working with Special Pixels](#Working-with-Special-Pixels)
      - [Related ISIS3 Applications](#Related-ISIS3-Applications)

<span id="Introduction-to-Special-Pixels"></span>

## Introduction to Special Pixels [¶](#Introduction-to-Special-Pixels)

-----

<span id="What-are-special-pixels"></span>

### What are special pixels? [¶](#What-are-special-pixels)

Special pixels are defined to distinguish valid pixels from non-valid
pixels in ISIS3. This is very important to scientists who evaluate the
density values, and draw conclusions about the physical properties of a
scene.

<span id="How-are-special-pixels-set"></span>

### How are special pixels set? [¶](#How-are-special-pixels-set)

There are two ways that [Digital Number
(DN)](https://github.com/robotprogrammer22/testWiki/wiki/DN) values are
set to special pixels in ISIS3:

  - **Instrument Special Pixels** : These types of special pixels are
    set during the ingestion of the data into ISIS3 because the acquired
    measurement either exceeded the dynamic range of the sensor based on
    its inherent properties (such as sensitivity) and settings (such as
    gain) or the measurement wasn't collected due to an instrument or
    transmission error.
      - *Low Instrument Saturation (
        [LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) )*
        : The sensor registered a value too low to be measured
        accurately (i.e. undersaturated).
      - *High Instrument Saturation (
        [HIS](https://github.com/robotprogrammer22/testWiki/wiki/HIS) )*
        : The sensor registered a value too high to be measured
        accurately (i.e. oversaturated).
      - *No Data Collected (
        [NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL)
        )* : The instrument did not collect a measurement due to an
        sensor malfunction (such as a damaged CCD element) or an error
        in transmission prevented the value from being recorded.
  - **Representation Special Pixels** : These types of special pixels
    are set due to being processed by ISIS3 applications that cause the
    DNs to fall outside the data range of the file, either due to
    settings defined by the user or the effects of the algorithms within
    the application.
      - *Low Representation Saturation (
        [LRS](https://github.com/robotprogrammer22/testWiki/wiki/LRS) )*
        : The resulting DN calculated by the application fall below the
        possible range of values (i.e. undersaturated).
      - *High Representation Saturation (
        [HRS](https://github.com/robotprogrammer22/testWiki/wiki/HRS) )*
        : The resulting DN calculated by the application are higher than
        the possible range of values (i.e. oversaturated).
      - *Data Removed (
        [NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL)
        )* : NULL values are set by an application when it removes data,
        such as during masking or geometric warping.

<span id="Special-Pixels-in-ISIS3"></span>

## Special Pixels in ISIS3 [¶](#Special-Pixels-in-ISIS3)

-----

<span id="How-many-special-pixel-values-exist-in-ISIS3"></span>

### How many special pixel values exist in ISIS3? [¶](#How-many-special-pixel-values-exist-in-ISIS3)

There are five special pixel values defined in the ISIS3 software system
for 16-bit and 32-bit data type. Each of the five special pixels is
denoted by a specific value that represents that specific type of
invalid data. **Having one of these special value is the only way ISIS3
can tell that a given pixel is in fact a special pixel of a particular
type.** The
[NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) special
pixel identifies pixels where either the instrument failed to collect
data, or data was removed or empty pixels created during processing. The
[LRS (Low Representation
Saturation)](https://github.com/robotprogrammer22/testWiki/wiki/LRS) and
[HRS (High Representation
Saturation)](https://github.com/robotprogrammer22/testWiki/wiki/HRS)
represent saturated pixels that fall outside the minimum and maximum
valid range of the file respectively. The [LIS (Low Instrument
Saturation)](https://github.com/robotprogrammer22/testWiki/wiki/LIS)
values represent pixels that fall below the lowest value the instrument
can accurately record. The [HIS (High Instrument
Saturation)](https://github.com/robotprogrammer22/testWiki/wiki/HIS)
values represent pixels that exceed the highest value the instrument can
accurately record. The table to the right shows each of the 5 special
pixel types and their corresponding numerical representations. Note that
8-bit data can only has two special pixel types, represented by values
of 0 ( [NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) ,
[LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) ,
[LRS](https://github.com/robotprogrammer22/testWiki/wiki/LRS) ) and 255
( [HIS](https://github.com/robotprogrammer22/testWiki/wiki/HIS) and
[HRS](https://github.com/robotprogrammer22/testWiki/wiki/HRS) ). Thus
8-bit data does not distinguish between
[NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) ,
[LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) , and
[LRS](https://github.com/robotprogrammer22/testWiki/wiki/LRS) pixels nor
between [HIS](https://github.com/robotprogrammer22/testWiki/wiki/HIS)
and [HRS](https://github.com/robotprogrammer22/testWiki/wiki/HRS)
pixels.

**Special Pixels in ISIS3** Visual refers to the apparent color of a
special pixel in an ISIS3 display application, such as **qview** .

| **Special Pixel Name**               | **32-bit** \* | **16-bit** | **8-bit** | **Visual** |
| ------------------------------------ | ------------- | ---------- | --------- | ---------- |
| NULL                                 | \-3.40282e+38 | \-32768    | 0         | black      |
| Low Representation Saturation (LRS)  | \-3.40282e+38 | \-32767    | 0         | black      |
| Low Instrument Saturation (LIS)      | \-3.40282e+38 | \-32766    | 0         | black      |
| High Instrument Saturation (HIS)     | \-3.40282e+38 | \-32765    | 255       | white      |
| High Representation Saturation (HRS) | \-3.40282e+38 | \-32764    | 255       | white      |

  - \* The 32-bit values representing different special pixels do differ
    just like those representing the 16-bit valus. However, the
    variations are on the last digit, and thus are not visible in this
    display since it does not show all 38 digits.

<span id="Are-the-special-pixel-values-propagated-between-different-bit-types"></span>

### Are the special pixel values propagated between different bit types? [¶](#Are-the-special-pixel-values-propagated-between-different-bit-types)

The special pixel values are converted without loss of information
between 16-bit and 32-bit data. See the chart above to see what the
values are set to after conversion from one bit type to the other. For
example, if a pixel in 16-bit data with a DN of -32766 (thus
representing an
[LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) pixel) is
converted to 32-bit data, its DN value will be changed to that value
representing an LIS pixel in 32-bit format. If the image is converted
from 16-bit or 32-bit to an 8-bit data type, then all the
[LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) ,
[LRS](https://github.com/robotprogrammer22/testWiki/wiki/LRS) , and
[NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) special
pixel have their values set to 0, and all
[HIS](https://github.com/robotprogrammer22/testWiki/wiki/HIS) and
[HRS](https://github.com/robotprogrammer22/testWiki/wiki/HRS) special
pixels have their values set to 255. Note that this conversion results
in a loss of information, as it is no longer possible to distinguish
between [LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) ,
[LRS](https://github.com/robotprogrammer22/testWiki/wiki/LRS) , and
[NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) pixels
since they all have the same pixel value of 0. Similarly, converting
from 16-bit or 32-bit to 8-bit will make it impossible to distinguish
between [HIS](https://github.com/robotprogrammer22/testWiki/wiki/HIS)
and [HRS](https://github.com/robotprogrammer22/testWiki/wiki/HRS)
pixels. Why?

<span id="Is-the-NULL-special-pixel-defined-as-0-for-all-bit-types"></span>

### Is the NULL special pixel defined as 0 for all bit types? [¶](#Is-the-NULL-special-pixel-defined-as-0-for-all-bit-types)

No. The [DN](https://github.com/robotprogrammer22/testWiki/wiki/DN)
value 0 is defined as
[NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) only in
an 8-bit file. For the 16-bit and 32-bit data, 0 is a valid
[DN](https://github.com/robotprogrammer22/testWiki/wiki/DN) \!

<span id="Interactive-Special-Pixel-Demonstration"></span>

## Interactive Special Pixel Demonstration [¶](#Interactive-Special-Pixel-Demonstration)

-----

<div id="isis-special-pixels" class="app-container">

</div>

<span id="Working-with-Special-Pixels"></span>

## Working with Special Pixels [¶](#Working-with-Special-Pixels)

-----

Q: *How do I find out if there are any special pixels in my file?*  
A: Statistics: **hist** & **stats**

There are two programs
[**stats**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/stats/stats.html)
and
[**hist**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/hist/hist.html)
that will provide statistics about the pixels of an image. The output
from stats looks like:

    Group = Results
        From                    = Intro2isis.cub
        Band                    = 1
        Average                 = 61.770642254011
        StandardDeviation       = 8.0295403784653
        Variance                = 64.473518689404
        Median                  = 62.0
        Mode                    = 66.0
        Skew                    = -0.085692730285373
        Minimum                 = 2.0
        Maximum                 = 252.0
        Sum                     = 76029592.0
        TotalPixels             = 1271424
        ValidPixels             = 1230837
        OverValidMaximumPixels  = 0
        UnderValidMinimumPixels = 0
        NullPixels              = 40587
        LisPixels               = 0
        LrsPixels               = 0
        HisPixels               = 0
        HrsPixels               = 0
    End_Group

**View your image:
[qview](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/qview/qview.html)**

You can also display the image on a monitor using the program
[**qview**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/qview/qview.html)
, and position the cursor over a very dark pixel. The
[DN](https://github.com/robotprogrammer22/testWiki/wiki/DN) displayed on
the screen will either be
[NULL](https://github.com/robotprogrammer22/testWiki/wiki/NULL) ,
[LIS](https://github.com/robotprogrammer22/testWiki/wiki/LIS) ,
[LRS](https://github.com/robotprogrammer22/testWiki/wiki/LRS) , or a
very low [DN](https://github.com/robotprogrammer22/testWiki/wiki/DN)
value. The [HIS](https://github.com/robotprogrammer22/testWiki/wiki/HIS)
and [HRS](https://github.com/robotprogrammer22/testWiki/wiki/HRS) pixels
will be displayed as white pixels on a monitor.

<span id="Related-ISIS3-Applications"></span>

## Related ISIS3 Applications [¶](#Related-ISIS3-Applications)

-----

  - [**hist**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/hist/hist.html)
  - [**stats**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/stats/stats.html)
  - [**qview**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/qview/qview.html)
  - [**isis2ascii**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/isis2ascii/isis2ascii.html)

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
