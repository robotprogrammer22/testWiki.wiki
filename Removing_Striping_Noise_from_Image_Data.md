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

<span id="Removing-Striping-Noise-from-Image-Data"></span>

# Removing Striping Noise from Image Data [¶](#Removing-Striping-Noise-from-Image-Data)

-----

  - [Removing Striping Noise from Image
    Data](#Removing-Striping-Noise-from-Image-Data)
      - [Removing Striping Noise](#Removing-Striping-Noise)
          - [Summary of the Method](#Summary-of-the-Method)
          - [Concepts](#Concepts)
          - [Related ISIS3 Applications](#Related-ISIS3-Applications)
          - [Some general tips for choosing the filter
            sizes](#Some-general-tips-for-choosing-the-filter-sizes)
      - [Destriping Exercise](#Destriping-Exercise)
          - [Example Images and Striping](#Example-Images-and-Striping)
          - [Challenge\!](#Challenge)
          - [Interactive Destripe
            Demonstration](#Interactive-Destripe-Demonstration)
      - [Destriping: Try it in ISIS3\!](#Destriping-Try-it-in-ISIS3)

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

[![Striping\_Noise\_Sample.jpg](attachments/thumbnail/940/500.png)](attachments/download/940/Striping_Noise_Sample.jpg "Striping_Noise_Sample.jpg")  
**Striping Noise Example**  
This Lunar Orbiter image contains horizontal striping noise due to the
scanning, output, and transmission phases of its collection.

<span id="Concepts"></span>

### Concepts [¶](#Concepts)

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

<span id="Related-ISIS3-Applications"></span>

### Related ISIS3 Applications [¶](#Related-ISIS3-Applications)

See the following ISIS3 documentation for information about the
applications you will need to use to perform this procedure:

  - [lowpass](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/lowpass/lowpass.html)
    - low pass filter application
  - [highpass](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/highpass/highpass.html)
    - high pass filter application
  - [algebra](https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/algebra/algebra.html)
    - used to add the results of the low and high pass filters

<span id="Some-general-tips-for-choosing-the-filter-sizes"></span>

### Some general tips for choosing the filter sizes [¶](#Some-general-tips-for-choosing-the-filter-sizes)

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

[![Striping\_closeup.jpg](attachments/thumbnail/941/500.png)](attachments/download/941/Striping_closeup.jpg "Striping_closeup.jpg")  
**Striping Close-up**  
Enlarged view to show the height of the striping. The blocks in the
scale bar along the left side of the image measure a 3 pixel by 3 pixel
area. The stripes are roughly 7 to 10 pixels high.

<span id="Destriping-Exercise"></span>

## Destriping Exercise [¶](#Destriping-Exercise)

-----

<span id="Example-Images-and-Striping"></span>

### Example Images and Striping [¶](#Example-Images-and-Striping)

The image used in this example is a sub-area of a Lunar Orbiter film
strip. The scanning, output, and transmission phases introduced some
striping noise.

[![Striping\_Noise\_Sample.jpg](attachments/thumbnail/940/500.png)](attachments/download/940/Striping_Noise_Sample.jpg "Striping_Noise_Sample.jpg")  
**Striping Noise Example**  
This Lunar Orbiter image contains horizontal striping noise due to the
scanning, output, and transmission phases of its collection

[![Striping\_Lowpass.jpg](attachments/thumbnail/946/500.png)](attachments/download/946/Striping_Lowpass.jpg "Striping_Lowpass.jpg")  
**Low pass Filter Results**  
This image is the result of running a low pass filter on the original
image, with a boxcar shape that is very wide but not very tall

[![Striping\_Highpass.jpg](attachments/thumbnail/945/500.png)](attachments/download/945/Striping_Highpass.jpg "Striping_Highpass.jpg")  
**High pass Filter Results**  
This image is the result of running a high pass filter on the original
image, with a boxcar shape that is very wide and very short

[![Striping\_Final.jpg](attachments/thumbnail/944/500.png)](attachments/download/944/Striping_Final.jpg "Striping_Final.jpg")  
**Image Sum**  
This image is the result of the low pass and high pass filtered images
added together

<span id="Challenge"></span>

### Challenge\! [¶](#Challenge)

Do you think you can get results as good as the ones shown above? Try
your hand at destriping the Lunar Orbiter image\!

<span id="Interactive-Destripe-Demonstration"></span>

### Interactive Destripe Demonstration [¶](#Interactive-Destripe-Demonstration)

<div id="isis-destripe" class="app-container">

</div>

<span id="Destriping-Try-it-in-ISIS3"></span>

## Destriping: Try it in ISIS3\! [¶](#Destriping-Try-it-in-ISIS3)

-----

Think you're ready to give the destriping procedure a whirl? Download
this portion of a Lunar Orbiter subframe below to the computer where you
have ISIS3 installed. The mosaic was created from scanned photographic
film strips collected by the Lunar Orbiter IV mission. The result of the
assembly of the strips into the mosaic is a repetetive striping through
the mosaic, which can be removed using the destriping procedure. Try
using the procedure you just learned to radiometrically correct the
mosaic by removing the striping that occurs in the mosaic.  
The mosaic is an ISIS3 cube compressed in a GZIP archive file. Use
gunzip to uncompress the cube. (Data source: [Lunar Orbiter Digitization
Project](http://astrogeology.usgs.gov/Projects/LunarOrbiterDigitization/)
)

**Download the Sample Data Here:**
[LO\_4090\_h1.cub.gz](attachments/download/955/LO_4090_h1.cub.gz)

</div>

<div class="attachments">

<div class="contextual">

</div>

[Striping\_Noise\_Sample.jpg](attachments/download/940/Striping_Noise_Sample.jpg)
[View](attachments/download/940/Striping_Noise_Sample.jpg "View")
<span class="size"> (124 KB) </span> <span class="author"> Jesse Mapel,
2016-05-31 03:29 PM </span>

[Striping\_closeup.jpg](attachments/download/941/Striping_closeup.jpg)
[View](attachments/download/941/Striping_closeup.jpg "View")
<span class="size"> (28.3 KB) </span> <span class="author"> Jesse Mapel,
2016-05-31 03:34 PM </span>

[Striping\_Final.jpg](attachments/download/944/Striping_Final.jpg)
[View](attachments/download/944/Striping_Final.jpg "View")
<span class="size"> (123 KB) </span> <span class="author"> Jesse Mapel,
2016-05-31 03:41 PM </span>

[Striping\_Highpass.jpg](attachments/download/945/Striping_Highpass.jpg)
[View](attachments/download/945/Striping_Highpass.jpg "View")
<span class="size"> (123 KB) </span> <span class="author"> Jesse Mapel,
2016-05-31 03:41 PM </span>

[Striping\_Lowpass.jpg](attachments/download/946/Striping_Lowpass.jpg)
[View](attachments/download/946/Striping_Lowpass.jpg "View")
<span class="size"> (14.6 KB) </span> <span class="author"> Jesse Mapel,
2016-05-31 03:41 PM </span>

[LO\_4090\_h1.cub.gz](attachments/download/955/LO_4090_h1.cub.gz)
<span class="size"> (3.09 MB) </span> <span class="author"> Jesse Mapel,
2016-05-31 04:02 PM </span>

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
