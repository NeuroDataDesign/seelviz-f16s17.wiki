# Introduction

The ClarityViz 1.0.1 module has two main components - the Analysis module and the Tractography module.  The Analysis module includes functions to:  

1. Download and save raw images, atlases, and registered images from the NeuroData servers.  
2. Generate visualizations (saved as htmls) for the registered brain images.  

The Tractography module includes functions to:  

1.  Load a local .nii file and convert it into a TIFF stack in a given folder.
2.  Load a folder filled with TIFF stacks as a numpy array.
3.  Convert a numpy array into a structure tensor for use in tractography.

Independently, functions defined within each module were written such that they can be used directly within Python 2 scripts or Jupyter notebook environments.  This Wiki page links to other pages that describe the details behind each function.

# Analysis  

## Downloading images from the NeuroData servers

### get_raw_brain