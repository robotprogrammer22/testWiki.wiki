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

<span id="The-Power-of-Spatial-Filters"></span>

# The Power of Spatial Filters [¶](#The-Power-of-Spatial-Filters)

-----

  - [The Power of Spatial Filters](#The-Power-of-Spatial-Filters)
      - [What is an image filter?](#What-is-an-image-filter)
      - [What is a 'Box Car'?](#What-is-a-Box-Car)
      - [The Low Pass Filter](#The-Low-Pass-Filter)
          - [The Basics of Low Pass
            Filters](#The-Basics-of-Low-Pass-Filters)
          - [The Algorithm](#The-Algorithm)
          - [Running ISIS3 lowpass](#Running-ISIS3-lowpass)
          - [Uses of the Low Pass Filter](#Uses-of-the-Low-Pass-Filter)
          - [Fill-in NULL pixels](#Fill-in-NULL-pixels)
          - [Similar Filters](#Similar-Filters)
      - [The High Pass Filter](#The-High-Pass-Filter)
          - [The Basics of High Pass
            Filters](#The-Basics-of-High-Pass-Filters)
          - [The Algorithm](#The-Algorithm-2)
          - [Running ISIS3 highpass](#Running-ISIS3-highpass)
          - [Uses of the High Pass
            Filter](#Uses-of-the-High-Pass-Filter)
          - [Similar Filters](#Similar-Filters-2)
      - [Removing Striping Noise](#Removing-Striping-Noise)
          - [Summary of the Method](#Summary-of-the-Method)
          - [Related ISIS Applications](#Related-ISIS-Applications)
          - [Some general tips for choosing the filter
            sizes:](#Some-general-tips-for-choosing-the-filter-sizes)
      - [Destriping Exercise](#Destriping-Exercise)
          - [Example Images and Striping](#Example-Images-and-Striping)
          - [Challenge\!](#Challenge)
          - [Interactive Destripe
            Demonstration](#Interactive-Destripe-Demonstration)
      - [Related ISIS3 Applications](#Related-ISIS3-Applications)
      - [Removing Seams from Mosaics](#Removing-Seams-from-Mosaics)
          - [Summary of the Method](#Summary-of-the-Method-2)
          - [Concepts](#Concepts)
          - [Some general tips for choosing the filter
            sizes:](#Some-general-tips-for-choosing-the-filter-sizes-2)
          - [Related ISIS3 Applications](#Related-ISIS3-Applications-2)
      - [Seam Removal Exercise](#Seam-Removal-Exercise)
          - [Challenge\!](#Challenge-2)

<span id="What-is-an-image-filter"></span>

## What is an image filter? [¶](#What-is-an-image-filter)

-----

[![Filter\_Comparison.jpg](attachments/thumbnail/883/300.png)](attachments/download/883/Filter_Comparison.jpg "Filter Comparison")

    This image shows a portion of the original image data (upper left), 
    and the results of three different filters applied to the original: 
    low pass (upper right), high pass (lower left), and sharpen (lower right)

In the most basic sense, a filter is a mechanism that removes something
from whatever passes through it. An image filter blocks or passes
through image data based on what kind of filter it is. A low pass filter
allows low frequency data, or data that does not change much from pixel
to neighboring pixel, to pass through, removing the high frequency data,
or data that changes rapidly from pixel to neighboring pixel.
Conversely, a high pass filter allows high frequency data to pass,
removing low frequency data.

Image filters have a wide variety of uses, such as noise removal, edge
enhancement, creating an embossed appearance, and making an image appear
crisper and sharper.

<span id="What-is-a-Box-Car"></span>

## What is a 'Box Car'? [¶](#What-is-a-Box-Car)

-----

[![Boxcar\_explaination.jpg](attachments/thumbnail/893/300.png)](attachments/download/893/Boxcar_explaination.jpg "Box Car Filtering Illustration")

    A filter processes each pixel in the image. The output pixel will be 
    at the same location as the pixel of the center of the box car. The 
    filter calculates the new output value of that pixel using all the 
    input pixels in the box car. The animation (linked below) illustrates 
    the movement of the filter application through the input image, and 
    where the box car neighborhood is located.

In general, image filters operate by performing a mathematical operation
on each pixel using the pixels surrounding it to generate the result.
For instance, a low pass filter changes the value of each pixel in the
image to the average of it and the pixels in its neighborhood.

The filter's box car size determines how big that neighborhood is. For
instance, a 3x3 box car is 3 samples (pixels wide) by 3 lines (pixels
high) with the target pixel in the center of the box car. The filter
moves through every pixel in the image, performing the same mathematical
operation using the surrounding pixels in its neighborhood, or box car,
to determine the target pixel’s new value.

Changing the box car size determines how features in the image are
affected. In general, small box cars affect small features, large box
cars affect large features, tall and narrow box cars affect vertical
features, and short and wide box cars affect horizontal features.

**View Animation:**

  - *Quicktime* (
    [WorkboxcarAnim\_001.mov](attachments/download/1083/WorkboxcarAnim_001.mov)
    )

  - *Windows Media* (
    [WorkboxcarAnim\_001.avi](attachments/download/1082/WorkboxcarAnim_001.avi)
    )

  - *MPEG 4* (
    [WorkboxcarAnim\_001.mp4](attachments/download/1081/WorkboxcarAnim_001.mp4)
    )

<span id="The-Low-Pass-Filter"></span>

## The Low Pass Filter [¶](#The-Low-Pass-Filter)

-----

<span id="The-Basics-of-Low-Pass-Filters"></span>

### The Basics of Low Pass Filters [¶](#The-Basics-of-Low-Pass-Filters)

A low pass filter allows low frequency data, or data that does not
change much from pixel to neighboring pixel, to pass through, removing
the high frequency data, or data that changes rapidly from pixel to
neighboring pixel. The visible result is the image appears blurred or
smoothed. The amount of blur depends on the size of the box car. Low
pass filters affect features smaller than the box car size. A small box
car will cause a slight blur and reduce the amount of difference between
small areas and their surrounding regions. For an image that contains a
lot of noise, such a filter would smooth out the image and reduce the
noise with minimal affect on large features in the image. A low pass
filter with large box car will affect large features in the image, and
will reduce or eliminate the smaller features.

  - [![Lowpass\_original.jpg](attachments/thumbnail/899.png)](attachments/download/899/Lowpass_original.jpg "Lowpass Original")  
    **Original** A portion of the original image

  - [![Lowpass\_3x3.jpg](attachments/thumbnail/894.png)](attachments/download/894/Lowpass_3x3.jpg "Lowpass 3x3")  
    **3x3 Low Pass Results** of a low pass filter using a 3 line by 3
    sample box car setting. Note the slight softening of edges and the
    tiniest craters begin to fade.

  - [![Lowpass\_7x7.jpg](attachments/thumbnail/895.png)](attachments/download/895/Lowpass_7x7.jpg "Lowpass 7x7")  
    **7x7 Low Pass Results** of a low pass filter using a 7 line by 7
    sample box car setting. Edges have softened, small craters are
    fading or obliterated.

  - [![Lowpass\_21x21.jpg](attachments/thumbnail/898.png)](attachments/download/898/Lowpass_21x21.jpg "Lowpass 21x21")  
    **21x21 Low Pass Results** of a low pass filter using a 21 line by
    21 sample box car setting. The image has blurred quite a bit, small
    craters have been obliterated, and larger craters and features are
    becoming difficult to discern.

<span id="The-Algorithm"></span>

### The Algorithm [¶](#The-Algorithm)

The mathematical operation the low pass filter performs in order to
achieve these effects is to replace each pixel in the image with the
average of all the pixel values in the box car.

<span id="Running-ISIS3-lowpass"></span>

### Running ISIS3 lowpass [¶](#Running-ISIS3-lowpass)

The ISIS3 **lowpass** application allows you to set what the low and
high values that will be included in this operation are and which types
of pixels will be changed by the operation. See the **lowpass**
documentation’s parameters section for a full list of parameters and
their description.

<span id="Uses-of-the-Low-Pass-Filter"></span>

### Uses of the Low Pass Filter [¶](#Uses-of-the-Low-Pass-Filter)

For remote sensing analysis, low pass filtering is useful for subduing
or removing detail and enhancing large features or albedo. Choose the
box car size based on the size of the details you wish to remove or
subdue. In image processing, low pass filters can serve to remove noise,
reduce resolution (without reducing the image size), or subdue details
in one step of a procedure. In more complicated image processing
procedures, the low pass filtered image can be used to return image hues
and coloring to the resulting image after other processing procedures
have removed them in the process of enhancing details.

<span id="Fill-in-NULL-pixels"></span>

### Fill-in NULL pixels [¶](#Fill-in-NULL-pixels)

The
[**lowpass**](http://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/lowpass/lowpass.html)
application can be used to replace [Special Pixels](Special_Pixels.html)
with the average of surrounding valid pixels. The average is computed
based on the boxcar size (line X sample) that is specified.

Example for filling-in NULL pixels:

    lowpass from=input_with_nulls.cub to=output_fill.cub samples=3 lines=3 filter=outside null=yes hrs=no his=no 
            lrs=no replacement=center

  - The average of valid pixels will be computed based on the size of
    the boxcar (line x sample)
  - The larger the boxcar size, the 'smoother' the resulting average
    will be
  - If the desired output is to fill with 'details', the approach would
    be to fill in with small boxcar sizes (3x3, 5x5) until the special
    pixel value areas are filled in.
  - If any special pixels assigned to be replaced remain in the output,
    lowpass can be applied consecutively until the desired special
    pixels are completely filled with surrounding averages.

<span id="Similar-Filters"></span>

### Similar Filters [¶](#Similar-Filters)

  - [**gauss**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/gauss/gauss.html)
    uses a weighted average to compute the new value for the target
    pixel, with the weight based on the Gaussian distribution as a
    function of the distance of the boxcar pixel from the target
  - [**noisefilter**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/noisefilter/noisefilter.html)
    determines what pixels are considered "noise" based on tolerances
    provided by the user, and replaces those noise pixels with either
    the average of the box car or a "null" value based on the user's
    choice
  - [**divfilter**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/divfilter/divfilter.html)
    divides the original image values by the average of the boxcar,
    equivilant to dividing the original image by the low pass filter
    results of the same image using the
    [**ratio**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/ratio/ratio.html)
    application

<span id="The-High-Pass-Filter"></span>

## The High Pass Filter [¶](#The-High-Pass-Filter)

-----

<span id="The-Basics-of-High-Pass-Filters"></span>

### The Basics of High Pass Filters [¶](#The-Basics-of-High-Pass-Filters)

The high pass filter allows high frequency data to pass through,
suppressing low frequency data. High pass filtering can be useful for
finding edges, enhancing lines and edges, or sharpening an image. Small
box cars will enhance small features and details. Large box cars will
allow large features to pass through, suppressing or eliminating smaller
features.

  - [![Highpass\_Original.jpg](attachments/thumbnail/908.png)](attachments/download/908/Highpass_Original.jpg "Highpass Original")  
    **Original** A portion of the original image

  - [![Highpass\_3x3.jpg](attachments/thumbnail/905.png)](attachments/download/905/Highpass_3x3.jpg "Highpass 3x3")  
    **3x3 High Pass Filter** Results of a high pass filter using a 3
    line by 3 sample box car setting. Edges are sharp and small features
    stand out, while larger features are neutral

  - [![Highpass\_7x7.jpg](attachments/thumbnail/906.png)](attachments/download/906/Highpass_7x7.jpg "Highpass 7x7")  
    **7x7 High Pass Filter** Results of a high pass filter using a 7
    line by 7 sample box car setting. Edges are sharp and larger
    features have been enhanced, while the largest features are neutral.

  - [![Highpass\_21x21.jpg](attachments/thumbnail/907.png)](attachments/download/907/Highpass_21x21.jpg "Highpass 21x21")  
    **21x21 High Pass Filter** Results of a high pass filter using a 21
    line by 21 sample box car setting. Edges are sharp and most features
    stand out, with only the largest changes remaining neutral.

<span id="The-Algorithm-2"></span>

### The Algorithm [¶](#The-Algorithm-2)

The mathematical operation the high pass filter performs in order to
achieve these effects is to replace each pixel in the image with the
difference between it and the average of all the pixel values in the box
car. This filter can be viewed as a kind of slope filter in that it
highlights pixels that have values that are different from their
neighboring pixels. The greater the difference, the higher or lower
(visually: brighter or darker) the output value will be.

<span id="Running-ISIS3-highpass"></span>

### Running ISIS3 highpass [¶](#Running-ISIS3-highpass)

The ISIS3
[**highpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/highpass/highpass.html)
application allows you to set what the low and high values that will be
included in the operation. You can also set the percentage of addback,
which will add the original image (weighted by the percent addback
chosen) to the high pass results. See the
[**highpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/highpass/highpass.html)
documentation’s parameters section for a full list of parameters and
their descriptions.

  - [![Highpass\_Original.jpg](attachments/thumbnail/908.png)](attachments/download/908/Highpass_Original.jpg "Highpass Original")  
    **Original** A portion of the original image

  - [![Highpass\_3x3\_50\_Addback.jpg](attachments/thumbnail/911.png)](attachments/download/911/Highpass_3x3_50_Addback.jpg "Highpass 3x3 50% Addback")  
    **3x3 High Pass Filter with 50% Addback** Results of a high pass
    filter using a 3 line by 3 sample box car setting with 50% of the
    original image values added to the high pass results.

  - [![Highpass\_3x3\_100\_Addback.jpg](attachments/thumbnail/910.png)](attachments/download/910/Highpass_3x3_100_Addback.jpg "Highpass 3x3 100% Addback")  
    **3x3 High Pass Filter with 100% Addback** Results of a high pass
    filter using a 3 line by 3 sample box car setting with 100% of the
    original image values added to the high pass results. The results
    appear similar to the original, but sharper.

<span id="Uses-of-the-High-Pass-Filter"></span>

### Uses of the High Pass Filter [¶](#Uses-of-the-High-Pass-Filter)

For remote sensing analysis, **high pass filtering** is useful for
reducing albedo features and enhancing structural details. Choose the
box car size based on the size of the structural details you wish to
enhance. In image processing, high pass filters can serve to sharpen a
fuzzy image when used with addback. In more complicated image processing
procedures, the high pass filtered image can be used to return image
details to the resulting image after other processing procedures have
removed them in the process of removing noise or artifacts.

<span id="Similar-Filters-2"></span>

### Similar Filters [¶](#Similar-Filters-2)

  - [**sharpen**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/lowpass/lowpass.html)
    is a specialized high pass filter that has a preset addback value of
    100%, resulting in an image which looks similar to the original, but
    crisper and sharper

<span id="Removing-Striping-Noise"></span>

## Removing Striping Noise [¶](#Removing-Striping-Noise)

-----

<span id="Summary-of-the-Method"></span>

### Summary of the Method [¶](#Summary-of-the-Method)

Destriping is a common procedure used on images to remove distracting
horizontal or vertical noise in an image. This type of destriping
involves running two filters on the original image creating two new
images, a low pass filtered image and a high pass filtered image, and
combining the results.

**Concepts**

If both a low pass and a high pass filter of the same size are run on an
image and then added together, the result will be the original image. If
the filter sizes are not the same the result will not be exactly the
same as the original. The goal in choosing sizes for the two filters is
to create an output for each without the unwanted striping. If this is
accomplished, when the filter outputs are added together the striping
will have been removed or subdued. If the sizes of the two filters
differ too much, artifacts may be introduced into the result. This type
of procedure works very well on horizontal and vertical striping, but is
not recommended for diagonal striping.

[![Striping\_Noise\_Sample.jpg](attachments/thumbnail/931/200.png)](attachments/download/931/Striping_Noise_Sample.jpg "Striping Noise Sample")

    Striping Noise Example This Lunar Orbiter image contains horizontal striping noise 
    due to the scanning, output, and transmission phases of its collection

<span id="Related-ISIS-Applications"></span>

### Related ISIS Applications [¶](#Related-ISIS-Applications)

See the following ISIS documentation for information about the
applications you will need to use to perform this procedure:

  - [**lowpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/lowpass/lowpass.html)
    - low pass filter application
  - [**highpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/highpass/highpass.html)
    - high pass filter application
  - [**algebra**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/algebra/algebra.html)
    - used to add the results of the low and high pass filters

<span id="Some-general-tips-for-choosing-the-filter-sizes"></span>

### Some general tips for choosing the filter sizes: [¶](#Some-general-tips-for-choosing-the-filter-sizes)

  - The **boxcar** shapes for both the low pass and high pass filters
    should be similar in shape to the striping. This is not a firm rule.
    The filter sizes can be opposite (i.e., long and short -vs- narrow
    and tall).

  - The size of the **low pass filter** should be large enough to
    completely encompass the problem, plus enough extra pixels to keep
    the average of any boxcar from being overly effected by the
    striping. A good rule of thumb to start with is a low pass boxcar
    size twice the size of the striping.

  - The size of the **high pass filter** should be small enough to
    completely fit inside the problem, minus enough pixels to keep the
    average of any boxcar from being overly effected by the striping. A
    good rule here is to make the high pass filter boxcar size less than
    one half the size of the striping.

[![Striping\_closeup.jpg](attachments/thumbnail/926/200.png)](attachments/download/926/Striping_closeup.jpg "Striping Closeup")

    Striping Close-up: Enlarged view to show the height of the striping. The blocks in the
    scale bar along the left side of the image measure a 3 pixel by 3 pixel area. The 
    stripes are roughly 7 to 10 pixels high.

<span id="Destriping-Exercise"></span>

## Destriping Exercise [¶](#Destriping-Exercise)

-----

<span id="Example-Images-and-Striping"></span>

### Example Images and Striping [¶](#Example-Images-and-Striping)

The image used in this example is a sub-area of a Lunar Orbiter film
strip. The scanning, output, and transmission phases introduced some
striping noise.

  - [![Striping\_Noise\_Sample.jpg](attachments/thumbnail/965.png)](attachments/download/965/Striping_Noise_Sample.jpg "Striping Noise Sample")  
    **Striping Noise Example** This Lunar Orbiter image contains
    horizontal striping noise due to the scanning, output, and
    transmission phases of its collection

  - [![Striping\_Lowpass.jpg](attachments/thumbnail/966.png)](attachments/download/966/Striping_Lowpass.jpg "Striping Lowpass")  
    **Low pass Filter Results** This image is the result of running a
    low pass filter on the original image, with a boxcar shape that is
    very wide but not very tall

  - [![Striping\_Highpass.jpg](attachments/thumbnail/967.png)](attachments/download/967/Striping_Highpass.jpg "Striping Highpass")  
    **High pass Filter Results** This image is the result of running a
    high pass filter on the original image, with a boxcar shape that is
    very wide and very short

  - [![Striping\_Final.jpg](attachments/thumbnail/968.png)](attachments/download/968/Striping_Final.jpg "Striping Final")  
    **Image Sum** This image is the result of the low pass and high pass
    filtered images added together

<span id="Challenge"></span>

### Challenge\! [¶](#Challenge)

Do you think you can get results as good as the ones shown above? Try
your hand at destriping the Lunar Orbiter image\!

<span id="Interactive-Destripe-Demonstration"></span>

### Interactive Destripe Demonstration [¶](#Interactive-Destripe-Demonstration)

<div id="isis-destripe" class="app-container">

</div>

<span id="Related-ISIS3-Applications"></span>

## Related ISIS3 Applications [¶](#Related-ISIS3-Applications)

-----

See the following ISIS3 documentation for information about the
applications you will need to use to perform this procedure:

  - [**lowpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/lowpass/lowpass.html)
    - low pass filter application
  - [**highpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/highpass/highpass.html)
    - high pass filter application
  - [**algebra**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/algebra/algebra.html)
    - used to add the results of the low and high pass filters

<span id="Removing-Seams-from-Mosaics"></span>

## Removing Seams from Mosaics [¶](#Removing-Seams-from-Mosaics)

-----

<span id="Summary-of-the-Method-2"></span>

### Summary of the Method [¶](#Summary-of-the-Method-2)

This method of seam removal involves:

1.  running a lowpass filter on the mosaicked images,
2.  running a highpass filter on the individual images that make up the
    mosaic, then mosaiking the highpass products together, and
3.  adding the lowpass mosaic to the highpass mosaic.

<span id="Concepts"></span>

### Concepts [¶](#Concepts)

The low pass filter run on the mosaic is used to pull out the overall
low frequency information (overall tone and shading, such as albedo) and
the high pass filters on the individual images that make up the mosaic
are used to get the high frequency information (surface feature details)
and normalize the differences between images. The goal when choosing
what filter size to use is to pick a filter which easily fits within all
the individual images and will not suppress any more data than is
necessary when added together.

Normally, if both a low pass and a high pass filter of the same size are
run on an image and the results added together, the result will be the
original image. However, if the filter sizes are not the same, the
result will not be exactly the same as the original. While this
procedure uses the same size boxcar for both the low pass and the high
pass filters, what makes the difference here is that the low pass is run
on the full mosaic and the high pass is run on the individual images.

<span id="Some-general-tips-for-choosing-the-filter-sizes-2"></span>

### Some general tips for choosing the filter sizes: [¶](#Some-general-tips-for-choosing-the-filter-sizes-2)

  - Both the lowpass and highpass filters boxcar shapes should be
    exactly the same.
  - The size of the filters should easily fit inside all the individual
    images

<span id="Related-ISIS3-Applications-2"></span>

### Related ISIS3 Applications [¶](#Related-ISIS3-Applications-2)

See the following ISIS3 documentation for information about the
applications you will need to use to perform this procedure:

  - [**lowpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/lowpass/lowpass.html)
    - low pass filter application
  - [**highpass**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/highpass/highpass.html)
    - high pass filter application
  - [**mapmos**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/mapmos/mapmos.html)
    - mosaic map projected images. Alternatively, use
    [**automos**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/automos/automos.html)
  - [**algebra**](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/algebra/algebra.html)
    - used to add the results of the low and high pass filters

<span id="Seam-Removal-Exercise"></span>

## Seam Removal Exercise [¶](#Seam-Removal-Exercise)

-----

The images used in this example are sub-areas of overlapping Io images.

[![Seam\_Removal\_Orig.jpg](attachments/thumbnail/913/300.png)](attachments/download/913/Seam_Removal_Orig.jpg "Original Mosaic")

    Original Mosaic: This mosaic shows the seams where images overlap

[![Seam\_Removal\_Result.jpg](attachments/thumbnail/914/300.png)](attachments/download/914/Seam_Removal_Result.jpg "Seam Removal Result")

    Seam Removal Result: This image is the result of the low-pass filtered mosaic and mosaicked high-pass filtered images added together.

<span id="Challenge-2"></span>

### Challenge\! [¶](#Challenge-2)

Do you think you can get results as good as the ones shown above? Try
your hand at removing the seams from the Io mosaic\!

<div id="isis-seams" class="app-container">

</div>

</div>

<div class="attachments">

<div class="contextual">

</div>

[Filter\_Comparison.jpg](attachments/download/883/Filter_Comparison.jpg)
[View](attachments/download/883/Filter_Comparison.jpg "View")
<span class="size"> (175 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 01:28 PM </span>

[Boxcar\_explaination.jpg](attachments/download/893/Boxcar_explaination.jpg)
[View](attachments/download/893/Boxcar_explaination.jpg "View")
<span class="size"> (51.6 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 01:48 PM </span>

[Lowpass\_3x3.jpg](attachments/download/894/Lowpass_3x3.jpg)
[View](attachments/download/894/Lowpass_3x3.jpg "View")
<span class="size"> (104 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 01:54 PM </span>

[Lowpass\_7x7.jpg](attachments/download/895/Lowpass_7x7.jpg)
[View](attachments/download/895/Lowpass_7x7.jpg "View")
<span class="size"> (61.8 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 01:54 PM </span>

[Lowpass\_21x21.jpg](attachments/download/898/Lowpass_21x21.jpg)
[View](attachments/download/898/Lowpass_21x21.jpg "View")
<span class="size"> (54.2 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 01:54 PM </span>

[Lowpass\_original.jpg](attachments/download/899/Lowpass_original.jpg)
[View](attachments/download/899/Lowpass_original.jpg "View")
<span class="size"> (176 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 01:54 PM </span>

[Highpass\_3x3.jpg](attachments/download/905/Highpass_3x3.jpg)
[View](attachments/download/905/Highpass_3x3.jpg "View")
<span class="size"> (174 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:06 PM </span>

[Highpass\_7x7.jpg](attachments/download/906/Highpass_7x7.jpg)
[View](attachments/download/906/Highpass_7x7.jpg "View")
<span class="size"> (176 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:07 PM </span>

[Highpass\_21x21.jpg](attachments/download/907/Highpass_21x21.jpg)
[View](attachments/download/907/Highpass_21x21.jpg "View")
<span class="size"> (183 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:07 PM </span>

[Highpass\_Original.jpg](attachments/download/908/Highpass_Original.jpg)
[View](attachments/download/908/Highpass_Original.jpg "View")
<span class="size"> (176 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:07 PM </span>

[Highpass\_3x3\_100\_Addback.jpg](attachments/download/910/Highpass_3x3_100_Addback.jpg)
[View](attachments/download/910/Highpass_3x3_100_Addback.jpg "View")
<span class="size"> (211 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:20 PM </span>

[Highpass\_3x3\_50\_Addback.jpg](attachments/download/911/Highpass_3x3_50_Addback.jpg)
[View](attachments/download/911/Highpass_3x3_50_Addback.jpg "View")
<span class="size"> (222 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:20 PM </span>

[Seam\_Removal\_Orig.jpg](attachments/download/913/Seam_Removal_Orig.jpg)
[View](attachments/download/913/Seam_Removal_Orig.jpg "View")
<span class="size"> (137 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:34 PM </span>

[Seam\_Removal\_Result.jpg](attachments/download/914/Seam_Removal_Result.jpg)
[View](attachments/download/914/Seam_Removal_Result.jpg "View")
<span class="size"> (82.4 KB) </span> <span class="author"> Marjorie
Hahn, 2016-05-31 02:35 PM </span>

[WorkboxcarAnim\_001.mp4](attachments/download/1081/WorkboxcarAnim_001.mp4)
<span class="size"> (671 KB) </span> <span class="author"> Ian Humphrey,
2016-06-01 01:06 PM </span>

[WorkboxcarAnim\_001.avi](attachments/download/1082/WorkboxcarAnim_001.avi)
<span class="size"> (193 KB) </span> <span class="author"> Ian Humphrey,
2016-06-01 01:06 PM </span>

[WorkboxcarAnim\_001.mov](attachments/download/1083/WorkboxcarAnim_001.mov)
<span class="size"> (639 KB) </span> <span class="author"> Ian Humphrey,
2016-06-01 01:06 PM </span>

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
