---
title: Data Management Guidance for Multisensor Tags
keywords: [ioos, metadata, netCDF, profiles, acoustic, video]
tags: [ioos, metadata, netCDF, profiles, acoustic, video]
toc: false
#permalink: index.html
summary: This page documents the guidelines for packaging multisensor tag data.
mermaid: true
---

# Multisensor Tags

This page documents the standard operating procedures (SOP) for formatting and submitting data collected from multsensor tags (eg. [DTAG](https://www2.whoi.edu/site/marinemammalbehaviorlab/dtag/), [CATS](https://www.wgough.com/cats-tag-information)).  Multisensor tags may collect a variety of different types of data. This SOP provides guidance on how to generate a standard netCDF file as well as how to package the ancillary data files in a way that ATN can ingest and generate applicable metadata.


## Workflow Overview

At a high level, multisensor tag data will be oragnized by the researcher and submitted to ATN following the workflow below.

The diagram below summarizes this workflow: 

EDIT THIS WORKFLOW TO DOCUMENT MULTISENSOR DATA FLOW
```mermaid

%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#007396',
      'primaryTextColor': '#fff',
      'primaryBorderColor': '#003087',
      'lineColor': '#003087',
      'secondaryColor': '#007396',
      'tertiaryColor': '#CCD1D1'
    }
  }
}%%

flowchart TD
    A[Animal-based profile data*] --> B[Data pre-processing]
    B --> C[Encode as BUFR message<br/>+ Generate Section 4 Table]
    C --> D{Data generated<br/>within last 96 hours?}
    D -->|Yes| E[Submit to National Data Buoy Center]
    D -->|No| F[Not submitted]
    E --> G[National Weather Service Telecommunication Gateway]
    G --> F[Global Telecommunications System]
```
*Please see the [ATN DAC Flow Overview](https://ioos.github.io/ioos-atn-data/overview.html) for the full ATN data flow.

## Data Scope

Multisensor tags can collect a variety of different types of data. This SOP provides guidance on how to generate a standardized netCDF file which contains the sensor data from the tag. The SOP also provides guidance on how to appropriately manage some common ancillary data collected with multisensor tags (eg. audio and video).

### Packing files

Due to the complex nature of multisensor tags and the variety of data collected during a deployment, below are some guidelines on how to package all the files into one complete resource.

Multisensor data packages should be organized into deployment by deployment packages. This helps reduce the amount of data contained in each package. 

At the highest level of the package, a netCDF file containing all of the sensor data must be provided. Guidance on the netCDF file structure and how to create it are documented [below](#netcdf).

Alongside the netCDF file, should be a 


High level description of a BagIt package:
```shell
         <deployment directory>/
         |
         +-- bagit.txt
         |
         +-- manifest-<algorithm>.txt
         |
         +-- [additional tag files]
         |
         +-- data/
         |     |
         |     +-- [payload files]
         |
         +-- [tag directories]/
               |
               +-- [tag files]
```

#### netCDF

DESCRIBE NETCDF AND LINK TO TEMPLATE

#### Audio Files

* Audio files should be compressed using [flac](https://xiph.org/flac/).
* Files should be named following this convention....
* Follow NCEI guidance on managing passive acoustic data <https://www.ncei.noaa.gov/products/passive-acoustic-data>.


#### Video Files

* Video files should be...

## Example Workflow

The following example illustrates how to standardize the output data from multisensor tags and package the files for submission to ATN. 

1. do this.
1. do that.
1. Package up all the files into a BagIt package.
1. Zip BagIt package and send to ATN following the guidance [below](#submitting-to-atn).

To package up all the files, you can use the following python code:

```python
import bagit

bag_info = {'title':'Blue whale Balaenoptera musculus (deployment id bw11_214a ) tagged with DTAG DTAG2 238 on 2011/08/02 15:10:25 in the Southern California Bight, Pacific Ocean as part of the project Southern California Behavioral Response Study',
            'contact':'Brandon Southall',
            'start_date':'2011-08-02T15:10:25Z',
            'end_date':'2011-08-02T17:08:45Z',
            'identifier':'238',
            }

bag = bagit.make_bag(
    bag_dir = "../../../../atn_dtag/ATN-IOOS example raw DTAG Dec26-20261208T155136Z-1-001/ATN-IOOS example raw DTAG Dec26",
    bag_info = bag_info,
    checksums=["sha256"],
    )
```

The variable `bag_info` should contain the following information:

EDIT TO WHAT WE NEED FOR ATN TO UNDERSTAND THE PACKAGE ENOUGH TO PROCESS

```python
bag_info = {'title':'TITLE OF THE DEPLOYMENT',
            'contact':'MAIN POINT OF CONTACT FOR THE DEPLOYMENT',
            'start_date':'START DATE OF THE DEPLOYMENT',
            'end_date':'END DATE OF THE DEPLOYMENT',
            'identifier':'UNIQUE IDENTIFIER FOR THE DEPLOYMENT',
            }
```

### Example Package

Below is an example of what a package from a multisensor deployment might look like once it is organized according to the guidelines above:

```
|   bag-info.txt
|   bagit.txt
|   manifest-sha256.txt
|   tagmanifest-sha256.txt
|
\---data
    |   bw11_214a.nc
    |
    +---processed and associated files
    |       AKS_6050_test - representative example of an ID photo.JPG
    |       bw11_214acal.mat
    |       bw11_214aprh.mat
    |       bw214a_quicklook.pdf
    |       might also be a focal follow csv or excel sheet.xlsx
    |
    +---raw compressed files
    |       bw11_214a011.dtg
    |       bw11_214a012.dtg
    |       ffsrdall.exe
    |
    \---unpacked files
            bw11_214a011.swv
            bw11_214a011.txt
            bw11_214a011.wav
            bw11_214a012.swv
            bw11_214a012.txt
            bw11_214a012.wav
            bw11_214alog.txt
```

## Submitting to ATN

DOCUMENT THE PROCESS FOR SUBMITTING THE PACKAGES TO ATN.
