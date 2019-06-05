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
Mars Reconnaissance Orbiter CTX
Data](projects/isis/wiki/Working_with_Mars_Reconnaissance_Orbiter_CTX_Data)
»

<div class="wiki wiki-page">

<span id="Isis-Cue-Label"></span>

# Isis Cue Label [¶](#Isis-Cue-Label)

    Object = IsisCube
      Object = Core
        StartByte   = 65537
        Format      = Tile
        TileSamples = 128
        TileLines   = 128
    
        Group = Dimensions
          Samples = 5000
          Lines   = 7168
          Bands   = 1
        End_Group
    
        Group = Pixels
          Type       = SignedWord
          ByteOrder  = Lsb
          Base       = 0.0
          Multiplier = 1.0
        End_Group
      End_Object
    
      Group = Instrument
        SpacecraftName        = Mars_Reconnaissance_Orbiter
        InstrumentId          = CTX
        TargetName            = Mars
        MissionPhaseName      = PSP
        StartTime             = 2006-11-19T04:01:27.976
        SpacecraftClockCount  = 0848376106:209
        OffsetModeId          = 196/187/185
        LineExposureDuration  = 1.877 <MSEC>
        FocalPlaneTemperature = 291.8 <K>
        SampleBitModeId       = SQROOT
        SpatialSumming        = 1
        SampleFirstPixel      = 0
      End_Group
    
      Group = Archive
        DataSetId           = MRO-M-CTX-2-EDR-L0-V1.0
        ProductId           = P01_001472_1747_XI_05S146W
        ProducerId          = MRO_CTX_TEAM
        ProductCreationTime = 2007-05-18T22:41:04
        OrbitNumber         = 1472
      End_Group
    
      Group = BandBin
        FilterName = BroadBand
        Center     = 0.65 <micrometers>
        Width      = 0.15 <micrometers>
      End_Group
    
      Group = Kernels
        NaifFrameCode       = -74021
        LeapSecond          = $base/kernels/lsk/naif0008.tls
        TargetAttitudeShape = $base/kernels/pck/pck00008.tpc
        TargetPosition      = Table
        InstrumentPointing  = Table
        Instrument          = Null
        SpacecraftClock     = $mro/kernels/sclk/MRO_SCLKSCET.00022.65536.tsc
        InstrumentPosition  = Table
        InstrumentAddendum  = $mro/kernels/iak/mroctxAddendum001.ti
        ShapeModel          = $base/dems/molaMarsPlanetaryRadius0002.cub
      End_Group
    End_Object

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
