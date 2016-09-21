# Clarity Module

## Overview
This module takes brain scans represented as CSV's and plots them into a 3d graph, generating nodes and edge. Then, the graph is converted into a more accessible key-value mapping between node id and node coordinates (x, y, z), as well as a listing of all the edges in an edge list like format that also keeps track of edge weights. 

The initial csv consists of data points of 4 values.  In the order they appear, they are: 

x coordinate, y coordinate, z coordinate, brightness

Brightness is essentially a pixel value between 0 and 255.

## Methods 




