# Terrain Extract
This repository stores code and configurations used to build Brad King's Terrain Extract and Token Refine executables with updated VXL and VTK code and build a python wrapper that allows usage of the Terrain Extract and Token Refine code in Python. 

## Table of Contents

* [Description](#description)
* [Usage](#usage)
* [Possible Future Improvements](#possible-future-improvements)
* [Compilation](#compilation)
* [Testing](#testing)
* [Development/Contributing](#developmentcontributing)
* [History](#history)
* [Credits](#credits)
* [Licence](#licence)
* [FAQ](#faq)

## Description
Terrain Extract and Token Refine are executables used for generating a terrain surface hypothesis about the terrain and landforms that might be obscured by vegetation in a LiDaR scan of an area. This code builds both executables as well as a `CPython` shared library that wraps the C++ code used to build the executable into a Python module that can be used in a Python script.

This code comes from abandoned [LiDaR code](https://gitlab.kitware.com/cmb/cmb/-/tree/v4.3.0/Source/LIDAR) in the 4.3.0 version of KitWare's Computational Model Builder ([CMB](https://www.computationalmodelbuilder.org/)). It uses KitWare's Visualization Toolkit ([VTK](https://vtk.org/)) and the Visual *something* Library ([VXL](https://vxl.github.io/)), especially v3p/netlib, rpl/rgtl, and rpl/rtvl, and the vtkLIDARReader code from KitWare's Simulation Model Toolkit ([SMTK](https://www.computationalmodelbuilder.org/smtk)). 

This is an update so that the code can be used on more recent architecture after updates to CMB which didn't include the LiDaR code, updates to VXL that depreciated its custom cross-platform version of the C++ standard library for the widely adopted C+\+11 standard, and depreciation of C+\+ auto pointers. It has been updated from [VXL 1.17.0](https://github.com/vxl/vxl/tree/v1.17.0) to [VXL 3.3.2](https://github.com/vxl/vxl/tree/v3.3.2), from [VTK 6.3](https://gitlab.kitware.com/vtk/vtk/-/tree/release-6.3) to [VTK 9.3.0](https://gitlab.kitware.com/vtk/vtk/-/tree/v9.3.0), and from [SMTK 1.2.0](https://github.com/Kitware/SMTK/blob/v1.2.0/smtk/extension/vtk/reader/vtkLIDARReader.h) vtkLIDARReader to [SMTK 3.3.0](https://github.com/Kitware/SMTK/blob/v3.3.0/smtk/extension/vtk/reader/vtkLIDARReader.h) vtkLIDARReader.

[Top](#terrain-extract)


