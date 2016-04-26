## Introduction

Symphony persists data in the [HDF5 file format](https://www.hdfgroup.org/HDF5/). This page details how a Symphony data file is organized.

## Overview
The figure below shows the basic structure of a Symphony data file. Each entity in a Symphony data file is represented as an HDF5 group. Each file comprises a single experiment entity, which is the only top level group.

<aside class="notice">
This is a simplified view of a data file. See details for more information.
</aside>

![overview](images/hdf5/overview.png)

## Details

### File
![file](images/hdf5/file.png)

### Experiment
![experiment](images/hdf5/experiment.png)

### Device
![device](images/hdf5/device.png)

### Source
![source](images/hdf5/source.png)

### Epoch Group
![epoch group](images/hdf5/epoch group.png)

### Epoch Block
![epoch block](images/hdf5/epoch block.png)

### Epoch
![epoch](images/hdf5/epoch.png)

### Background
![background](images/hdf5/background.png)

### Response
![background](images/hdf5/response.png)

### Stimulus
![background](images/hdf5/stimulus.png)

### Resource
![resource](images/hdf5/resource.png)
