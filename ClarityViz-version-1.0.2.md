# Introduction

The ClarityViz 1.0.2 module has two main components - the [Analysis module](https://github.com/NeuroDataDesign/seelviz/blob/gh-pages/Tony/scripts/analysis.py) and the [Tractography module](https://github.com/NeuroDataDesign/seelviz/blob/gh-pages/Tony/scripts/tractography_latest.py).  The Analysis module includes functions to:  

1. Download and save raw images, atlases, and registered images from the NeuroData servers.  
2. Generate visualizations (saved as htmls) for the registered brain images.  

The Tractography module includes functions to:  

1.  Load a local .nii file and convert it into a TIFF stack in a given folder.
2.  Load a folder filled with TIFF stacks as a numpy array.
3.  Convert a numpy array into a structure tensor for use in tractography.

Independently, functions defined within each module were written such that they can be used directly within Python 2 scripts or Jupyter notebook environments.  This Wiki page links to other pages that describe the details behind each function.

# Analysis  

## Functions for downloading images from the NeuroData servers

### get_raw_brain  
Gets a raw brain with its default channel from the NeuroData servers.   Note that all download functions requires the path to a .pem file containing a key for accessing NeuroData's servers.  To create an account and make a .pem file go [here](https://dev.neurodata.io/nd/ocp/accounts/login/).

* Parameter: inToken (String representation of a raw brain on NeuroData's servers)
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: resolution (Resolution to download brain, defaults to 5)  
* Parameter: save (Boolean on whether to save a local copy of the image, defaults to False)  
* Parameter: output_path (String representation to output path for where to save file if save = True)  
* Return: inImg (The brain of interest as an sitk image)

        def get_raw_brain(inToken, resolution=5, save=False, output_path=None):
            """
            Gets raw brain from inToken from NeuroData servers (must be valid token).
            :param inToken: The token for the brain of interest, from NeuroData.
            :param cert_path: "/cis/project/clarity/code/ndreg/userToken.pem" Path to the pem certificate.
            :param save: Boolean that determines whether to save a local copy, defaults to false
            :param output_path: Path to save the local brain image, defaults to none.
            :return inImg: The brain image of interest.
            """
            server = "dev.neurodata.io"
            userToken = txtRead(cert_path).strip()
            
            inImg = imgDownload(inToken, resolution=5, server=server, userToken=userToken)
            if output_path == None:
                output_path = inToken + "_raw.nii"
            if save:
                imgWrite(inImg, str(output_path))

            return inImg

### get_atlas_brain  
Gets the average channel atlas brain (currently [Allen Rat Atlas version 3](http://help.brain-map.org/display/mousebrain/Documentation)) from the NeuroData servers, for use for showing the raw images of the reference atlas.

* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: save (Boolean on whether to save a local copy of the image, defaults to False)  
* Parameter: output_path (String representation to output path for where to save file if save = True)  
* Return: refImg (The atlas average channel as an sitk image)

        def get_atlas(save=False, output_path=None):
            """
            Gets average channel atlas from NeuroData servers (defaults to ara3).
            :param save: Boolean that determines whether to save a local copy, defaults to false
            :param cert_path: "/cis/project/clarity/code/ndreg/userToken.pem" Path to the pem certificate.
            :param output_path: Path to save a copy of the atlas image, defaults to none.
            :return refImg: The average atlas image.
            """
            refToken = "ara3"
            server = "dev.neurodata.io"
            userToken = txtRead(cert_path).strip()
            
            refImg = imgDownload(refToken, channel="average", server=server, userToken=userToken)
            # Saving annotations
            if output_path == None:
                output_path = "atlas/ara3_average.nii"
            if save:
                imgWrite(refImg, str(output_path))
            return refImg

### get_atlas_annotate  
Gets the annotation channel atlas from the NeuroData servers, for use later on when we need to find the regions present in a registered and aligned brain image.

* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: save (Boolean on whether to save a local copy of the image, defaults to False)  
* Parameter: output_path (String representation to output path for where to save file if save = True)  
* Return: refImg (The atlas annotation channel as an sitk image)

        def get_atlas_annotate(save=False, output_path=None):
            """
            Gets annotation channel atlas from NeuroData servers (defaults to ara3).
            :param save: Boolean that determines whether to save a local copy, defaults to false
            :param cert_path: "/cis/project/clarity/code/ndreg/userToken.pem" Path to the pem certificate.
            :param output_path: Path to save a copy of the annotation atlas image, defaults to none.
            :return refImg: The annotation atlas image.
            """
            refToken = "ara3"
            server = "dev.neurodata.io"
            userToken = txtRead(cert_path).strip()
        
            refImg = imgDownload(refToken, channel="annotation", server=server, userToken=userToken)
            # Saving annotations
            if output_path == None:
                output_path = "atlas/ara3_annotation.nii"
            if save:
                imgWrite(refImg, str(output_path))
            return refImg

### get_registered  
If a brain token was already registered (publicly available tokens which include already-registered brains can be checked at this link [here](https://dev.neurodata.io/nd/ca/public_tokens/), the processing and visualizations can be generated much more quickly by avoiding running the LDDMM process.  We do this by downloading the already-LDDMM'd results from the NeuroData servers.

* Parameter: token (String representation of a **registered brain** on NeuroData's servers)  
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Return: download (The downloaded registered brain as an sitk image)

        def get_registered(token):
            """
            Gets a copy of the already-registered brain from the NeuroData servers.  This is the equivalent of the inAnnoImg
            that Kwame uploads after he completes registration.  Must be on this list: https://dev.neurodata.io/nd/ca/public_tokens/
            :param token: The token for the registered brain of interest.
            :param cert_path: Certification path for access to NeuroData.
            :return inAnnoImg: The SITK image of inAnnoImg that results after LDDMM. 
            """
                    
            # Load certification and server details
            registeredToken = token;
            server = "dev.neurodata.io";
            userToken = txtRead(cert_path).strip()
    
            print("Getting registered brain from server...");
    
            download = imgDownload(registeredToken, server=server, userToken=userToken);
    
            print("Saving local copy of registered brain...");
    
            # Saving registered image
            location = "img/" + token + "_regis.nii"
            imgWrite(download, str(location));
    
            return download;

##  Function for LDDMM registration

### register
Manually register a raw brain with LDDMM following the ndreg processing tutorials (see Jupyter example [here](https://github.com/neurodata/ndreg/blob/master/doc/s275_Registration.ipynb)).  This process is time intensive and requires significant memory.

* Parameter: token (String representation of a raw brain on NeuroData's servers)  
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: orientation (String representation of orientation (such as LSA, RPS, etc).
* Parameter: resolution (Integer value corresponding to size with which we download the image from NeuroData's server)
* Return: inImg_lddmm, refAnnoImg (The raw image after LDDMM and the reference annotated image, respectively)

        def register(token, cert_path, orientation, resolution=5, raw_im=None, atlas=None, annotate=None):
            """
            Saves fully registered brain as token + '_regis.nii' and annotated atlas as '_anno.nii'.
            :param token: The token for the brain of interest.
            :param cert_path: Certification path
            :param orientation: The orientation of the brain (e.g. LSA, RPS).
            :param resolution: Desired resolution of the image (1 - 5).
            :param raw_im: Defaults to None, can take a copy of a brain image from get_raw_brain.
            :param atlas: Defaults to None, can take a copy of the atlas reference image ("average" channel).
            :param annotate: Defaults to None, can take a copy of the atlas annotated image ("annotated" channel).
            :return:
            """
    
            # Load certification and find raw atlas/annotated channel/raw data
            refToken = "ara3"
            server = "dev.neurodata.io"
            userToken = txtRead(cert_path).strip()

            print("Getting data from server...");
    
            if raw_im == None:
                inImg = imgDownload(token, resolution=resolution, server=server, userToken=userToken)
            else:
                inImg = raw_im;
    
            if atlas == None:
                refImg = imgDownload(refToken, channel="average", server=server, userToken=userToken)
            else:
                refImg = atlas;
    
            if annotate == None:
                refAnnoImg = imgDownload(refToken, channel="annotation", server=server, userToken=userToken)
            else:
                refAnnoImg = annotate;
        
            print inImg.GetSize();
            print refImg.GetSize();

            global original_spacing;
            original_spacing = original_spacing + inImg.GetSpacing();

            inImg.SetSpacing(np.array(inImg.GetSpacing())*1000) ### wtf??

            print("Finished data acquisition...");
    
            # resampling CLARITY image
            inImg = imgResample(inImg, spacing=refImg.GetSpacing())

            # reorienting CLARITY image
            inImg = imgReorient(inImg, orientation, "RSA")

            # Thresholding
            (values, bins) = np.histogram(sitk.GetArrayFromImage(inImg), bins=100, range=(0, 500))

            counts = np.bincount(values)
            maximum = np.argmax(bins)
            print(maximum)
            print(counts)

            lowerThreshold = maximum
            upperThreshold = sitk.GetArrayFromImage(inImg).max() + 1

            print("lower and upper thresholds:");
            print(lowerThreshold)
            print(upperThreshold)

            inImg = sitk.Threshold(inImg, lowerThreshold, upperThreshold, lowerThreshold) - lowerThreshold

            # Generating CLARITY mask
            print("Begin CLARITY mask generation...");
            (values, bins) = np.histogram(sitk.GetArrayFromImage(inImg), bins=1000)
            cumValues = np.cumsum(values).astype(float)
            cumValues = (cumValues - cumValues.min()) / cumValues.ptp()

            maxIndex = np.argmax(cumValues > 0.95) - 1
            threshold = bins[maxIndex]

            inMask = sitk.BinaryThreshold(inImg, 0, threshold, 1, 0)

            # Affine Transformation
            print("Begin affine transformation...");
            spacing = [0.1, 0.1, 0.1]
            refImg_ds = imgResample(refImg, spacing=spacing)

            inImg_ds = imgResample(inImg, spacing=spacing)

            inMask_ds = imgResample(inMask, spacing=spacing, useNearest=True)
    
            print inImg_ds.GetSize()
            print refImg_ds.GetSize()

            affine = imgAffineComposite(inImg_ds, refImg_ds, inMask=inMask_ds, iterations=100, useMI=True, verbose=True)

            inImg_affine = imgApplyAffine(inImg, affine, size=refImg.GetSize())

            inMask_affine = imgApplyAffine(inMask, affine, size=refImg.GetSize(), useNearest=True)

            # LDDMM Registration
            print("Begin LDDMM...");
            inImg_ds = imgResample(inImg_affine, spacing=spacing)
            inMask_ds = imgResample(inMask_affine, spacing=spacing, useNearest=True)
            (field, invField) = imgMetamorphosisComposite(inImg_ds, refImg_ds, inMask=inMask_ds, alphaList=[0.05, 0.02, 0.01],
                                                  useMI=True, iterations=100, verbose=True)
            inImg_lddmm = imgApplyField(inImg_affine, field, size=refImg.GetSize())
            inMask_lddmm = imgApplyField(inMask_affine, field, size=refImg.GetSize(), useNearest=True)

            # Saving registered image
            location = "img/" + token + "_regis.nii"
            imgWrite(inImg_lddmm, str(location))

            # Saving annotations
            location = "img/" + token + "_anno.nii"
            imgWrite(refAnnoImg, str(location))
    
            #debugging:
            print "Completed registration!"
    
            return inImg_lddmm, refAnnoImg

##  Functions for data processing

###  apply_CLAHE
This method applies openCV's contrast-limited adaptive histogram equalization to increase the difference between regions of the brain.  An explanation of the CLAHE method can be read [here](http://docs.opencv.org/3.1.0/d5/daf/tutorial_py_histogram_equalization.html).  

* Parameter: input_path (String to path of registered .nii of the brain)  
* Return: im_clahe (post-CLAHE image array)  

        def apply_clahe(input_path):
            """
            Applies clahe to the specified brain image.
            :param input_path: The path to the registered .nii file of the brain.
            :return: The clahe image array.
            """
            im = nib.load(input_path)
            im = im.get_data()

            x_value = im.shape[0]
            y_value = im.shape[1]
            z_value = im.shape[2]

            im_flat = im.reshape(-1)

            clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
            cl1 = clahe.apply(im_flat)
    
            #c11 = exposure.equalize_adapthist(im_flat, clip_limit=2.0);

            im_clahe = cl1.reshape(x_value, y_value, z_value)
            #debugging:
            print "Completed CLAHE!"
    
            return im_clahe

###  downsample  
Downsample randomly selects "num_points" of the brightest points from the original image and returns a numpy array points as with x, y, z, brightness as its columns.  

* Parameter: im (Numpy array representing brain after im_clahe, or can be loaded from .nii)  
* Parameter: num_points (Number of final "brightest points" maximum to consider in the later CSVs).
* Return: points (numpy array with x, y, z, brightness).

        def extract_bright_points(im, num_points=10000, bp_percentile=0.75, optimize=True):
            """
            Function to extract points data from a np array representing a brain (i.e. an object loaded
            from a .nii file).
            :param im: The image array.
            :param num_points: The desired number of points to be downsampled to.
            :param bp_percentile: The bright points percentile.
            :param optimize:
            :return: The bright points in a np array.
            """
            # obtaining threshold
            (values, bins) = np.histogram(im, bins=1000)
            cumValues = np.cumsum(values).astype(float)
            cumValues = (cumValues - cumValues.min()) / cumValues.ptp()

            maxIndex = np.argmax(cumValues > bp_percentile) - 1
            threshold = bins[maxIndex]
            print(threshold)

            total = im.shape[0] * im.shape[1] * im.shape[2]
            print("(This will take couple minutes)")
            # threshold
            im_max = np.max(im)
            filt = im > threshold
            # a is just a container to hold another value for ValueError: too many values to unpack
            # x, y, z, a = np.where(filt)
            t = np.where(filt)
            x = t[0]
            y = t[1]
            z = t[2]
            v = im[filt]
            #     if optimize:
            #         self.discardImg()
            #     v = np.int16(255 * (np.float32(v) / np.float32(self._max)))
            l = v.shape
            print("Above threshold=%d" % (l))
            # sample

            total_points = l[0]
            print('total points: %d' % total_points)

            if not 0 <= num_points <= total_points:
                raise ValueError("Number of points given should be at most equal to total points: %d" % total_points)
            fraction = num_points / float(total_points)

            points = np.vstack([x, y, z, v])
            points = np.transpose(points)

            # reverse sorting (high to low) by the 4th column, brightness
            points = points[points[:,3].argsort()[::-1]]
            print("post percentile threshold num points: %d" % (points.shape[0]))

            # if number of bright points is > than num_points requested, curtail the array
            if len(points) > num_points:
                points = points[0:num_points]

            print("final num points: %d" % (points.shape[0]))
            print("Finished")
            return points

###  save_points
This helper function saves the points numpy array input as a CSV for use later in the pipeline.

* Parameter: points (numpy array with x, y, z, brightness, from downsample function)  
* Parameter: output_path (location of where to save points CSV).

        def save_points(points, output_path):
            """
            Saves the points to a csv file.
            :param points:
            :param output_path:
            :return:
            """
            if not os.path.exists('points'):
                os.makedirs('points')
            np.savetxt(output_path, points, fmt='%d', delimiter=',')

##  Functions for plotting

###  generate_pointcloud
The most naive plot, a point-cloud representation of however many brightest points were subsampled from the CSV.  An example  [here](http://nbviewer.jupyter.org/github/NeuroDataDesign/seelviz/blob/gh-pages/Tony/html/april10/s275_to_ara3_pointcloud.html) is the result for s275 (note that s275 was a subset of a brain).

* Parameter: points_path (filepath to CSV from save_points)  
* Parameter: output_path (location of where to save pointcloud html).

        def generate_pointcloud(points_path, output_path):
            """
            Generates the plotly scatterplot html file from the csv file.
            :param points_path: Filepath to points csv.
            :param output_path: Filepath for where to save output html.
            :param resolution: Resolution for spacing (see openConnecto.me spacing)
            :return:
            """
            # Type in the path to your csv file here
            thedata = None
            thedata = np.genfromtxt(points_path,
                delimiter=',', dtype='int', usecols = (0,1,2), names=['a','b','c'])

            # Set tupleResolution to resolution input parameter
            #tupleResolution = resolution;

            # EG: for Aut1367, the spacing is (0.01872, 0.01872, 0.005).
            #xResolution = tupleResolution[0]
            #yResolution = tupleResolution[1]
            #zResolution = tupleResolution[2]
            # Now, to get the mm image size, we can multiply all x, y, z
            # to get the proper mm size when plotting.

            trace1 = Scatter3d(
                x = [x for x in thedata['a']], #removed x in xResolution, etc
                y = [x for x in thedata['b']],
                z = [x for x in thedata['c']],
                mode='markers',
                marker=dict(
                    size=1.2,
                    color='cyan',                # set color to an array/list of desired values
                    colorscale='Viridis',   # choose a colorscale
                    opacity=0.15
                )
            )

            data = [trace1]
            layout = Layout(
                margin=dict(
                    l=0,
                    r=0,
                    b=0,
                    t=0
                ),
                paper_bgcolor='rgb(0,0,0)',
                plot_bgcolor='rgb(0,0,0)'
            )

            fig = Figure(data=data, layout=layout)

            if not os.path.exists('output'):
                os.makedirs('output');

            plotly.offline.plot(fig, filename=output_path)

### get_regions
This helper function appends a column to the CSV, with the additional column representing the regionID in the atlas for each x, y, z position.

* Parameter: points_path (filepath to CSV from save_points)  
* Parameter: anno_path (filepath to annotation CSV from get_atlas_annotate with save = True)  
* Parameter: p (original points data with an addtional column being the regionIDs).

        def get_regions(points_path, anno_path, output_path):
            """
            Function for getting the array of points with region as the fifth column.
            :param points_path: File path for the points csv.
            :param anno_path: File path for the annotations csv.
            :param output_path: Output file path for where to save the regions csv.
            :return: Array with additional 5th column being the region IDs.
            :return uniq: List containing regionIDs of all unique regions
            """
            atlas = nib.load(anno_path)  # <- atlas .nii image
            atlas_data = atlas.get_data()

            points = np.genfromtxt(points_path, delimiter=',', dtype=int)

            locations = points[:, 0:3]

            regions = []

            # getting the region numbers
            for i in range(len(locations)):
                point = locations[i]
                region = atlas_data[point[0], point[1], point[2]]
                regions.append(region)

            outfile = open(output_path, 'w')
            infile = open(points_path, 'r')
            for i, line in enumerate(infile):
                line = line.strip().split(',')
                outfile.write(",".join(line) + "," + str(
                    regions[i]) + "\n")  # adding a 5th column to the original csv indicating its region (integer)
            infile.close()
            outfile.close()

            print len(regions)
            #     print regions[0:10]
            uniq = list(set(regions))
            numRegions = len(uniq)
            print('num unique regions: %d' % len(uniq))
            print uniq

            p = np.genfromtxt(output_path, delimiter=',')
            return p, uniq

###  create_graph
This helper function loads the CSV into networkX and calculates epsilon-ball connectivity using a set radius.  The current process takes a long time.  The function returns a networkX object and also saves a .graphml file.

* Parameter: points_path (filepath to CSV from save_points)  
* Parameter: radius (radius for consideration to make epsilon ball)  
* Parameter: output_filename (name with which to save the graphml file)  
* Return: g (networkx object that has the node/edge information)  

        def create_graph(points_path, radius=20, output_filename=None):
            """
            Function for creating networkx graph object using epsilon ball to find edges.
            Saves to a .graphml if output_filename is specified.
            :param points_path:
            :param radius:
            :param output_filename:
            :return:
            """
            points = np.genfromtxt(points_path, delimiter=',', dtype='int')

            g = nx.Graph()

            for i in range(len(points)):
                #         if i % 3000 == 0:
                #             print('ahhh: %d' % i)
                coordi = points[i][0:3]
                intensityi, regioni = points[i][3:5];
                # save node name as string because when loading from .graphml file, it's hard to load tuple names
                namei = str(list(coordi))
                g.add_node(namei)
                g.node[namei]['intensity'] = int(intensityi)
                g.node[namei]['region'] = int(regioni)
                g.node[namei]['coord'] = namei

                for j in range(i + 1, len(points)):
                    #             if j % 3000 == 0:
                    #                 print('ahhh: %d' % j)
                    coordj = points[j][0:3]
                    intensityj, regionj = points[j][3:5]
                    namej = str(list(coordj))

                    dist = np.linalg.norm(coordi - coordj)

                    # if the distance is within the radius
                    if dist < radius:
                        g.add_node(namej)
                        g.node[namej]['intensity'] = int(intensityj)
                        g.node[namej]['region'] = int(regionj)
                        g.node[namej]['coord'] = namej

                        g.add_edge(namei, namej, weight=float(dist))

            print('finished creating graph, now about to save to graphml.')

            if not os.path.exists('graphml'):
                os.makedirs('graphml');

            if output_filename != None:
                nx.write_graphml(g, output_filename)

            return g

###  plot_graphml3d
This function plots the networkX object from its helper function.  An example plot can be seen [here](http://nbviewer.jupyter.org/github/NeuroDataDesign/seelviz/blob/gh-pages/Tony/html/april10/s275_to_ara3_edgegraph.html) for s275 (again, this is a subset of the brain).

* Parameter: g (networkX graph from create_graph function)  
* Parameter: show (Boolean that defaults to False, if True will plot in-line in Jupyter notebook)
* Parameter: output_path (filepath to which the .html will be saved)  

        def plot_graphml3d(g, show=False, output_path=None):
            """
            Plotting networkx graph.  output_path should end in '.html'.
            """
            # grab the node positions from the graphML file
            V = nx.number_of_nodes(g)
            attributes = nx.get_node_attributes(g, 'coord')
            node_positions_3d = pd.DataFrame(columns=['x', 'y', 'z'], index=range(V))
            i = 0
            for key, val in enumerate(attributes):
                n = ast.literal_eval(val)
                node_positions_3d.loc[i] = [int(n[0]), int(n[1]), int(n[2])]
                i += 1

            # grab edge endpoints
            edge_x = []
            edge_y = []
            edge_z = []

            for e in g.edges():
                # Changing tuple to list
                source_pos = ast.literal_eval(g.node[e[0]]['coord'])
                target_pos = ast.literal_eval(g.node[e[1]]['coord'])

                edge_x += [source_pos[0], target_pos[0], None]
                edge_y += [source_pos[1], target_pos[1], None]
                edge_z += [source_pos[2], target_pos[2], None]

            # node style
            node_trace = Scatter3d(x=[x for x in node_positions_3d['x']],
                                   y=[x for x in node_positions_3d['y']],
                                   z=[x for x in node_positions_3d['z']],
                                   mode='markers',
                                   # name='regions',
                                   marker=Marker(symbol='dot',
                                                 size=6,
                                                 opacity=0.5,
                                                 color='purple'),
                                   # text=[str(r) for r in range(V)],
                                   # text=atlas_data['nodes'],
                                   hoverinfo='text')

            # edge style
            edge_trace = Scatter3d(x=edge_x,
                                   y=edge_y,
                                   z=edge_z,
                                   mode='lines',
                                   line=Line(color='cyan', width=1),
                                   hoverinfo='none')

            # axis style
            axis = dict(showbackground=False,
                        showline=False,
                        zeroline=False,
                        showgrid=False,
                        showticklabels=False)

            plot_title = 'graphml plot'
            # overall layout
            layout = Layout(title=plot_title,
                            width=800,
                            height=900,
                            showlegend=False,
                            scene=Scene(xaxis=XAxis(axis),
                                        yaxis=YAxis(axis),
                                        zaxis=ZAxis(axis)),
                            margin=Margin(t=50),
                            hovermode='closest',
                            paper_bgcolor='rgba(0,0,0,0)',
                            plot_bgcolor='rgb(255,255,255)')

            data = Data([node_trace, edge_trace])
            fig = Figure(data=data, layout=layout)
            if show:
                iplot(fig, validate=False)

            if output_path != None:
                plotly.offline.plot(fig, filename=output_path)

###  generate_region_graph  
This function generates a color plot showing the various different regions of the brain.  It relies on having a [CSV file](https://github.com/NeuroDataDesign/seelviz/blob/gh-pages/ccf/natureCCFOhedited.csv) of the latest araccf3 atlas which converts regionIDs to their formal scientific names (this CSV was generated by using the Allen Brain Atlas API).  An example of a multi-colored output can be seen [here](http://nbviewer.jupyter.org/github/NeuroDataDesign/seelviz/blob/gh-pages/Tony/html/april13/s275_to_ara3_regions.html).

* Parameter: token (name of original input token)  
* Parameter: points_path (filepath to the edited region_csv)
* Parameter: output_path (filepath to which the .html will be saved) 

        def generate_region_graph(token, points_path, output_path=None):
            """
            Creates a plotly scatterplot of the brain with traces of each region, and saves if
            output_path is specified
            :param token: The token (e.g. Aut1367)
            :param points_path: The path to the previously generated points csv with regions as the fifth column.
            :param output_path: The path to save the output plotly html file to.
            :return: The plotly figure.
            """
            font = {'weight': 'bold',
                    'size': 18}

            matplotlib.rc('font', **font)

            #     points_path = 'Fear199_regions.csv'
            thedata = np.genfromtxt(points_path, dtype=int, delimiter=',')
            # deleting the brightness column
            thedata = np.delete(thedata, [3], axis=1)

            # Set tupleResolution to resolution input parameter
            #     tupleResolution = resolution;

            # EG: for Aut1367, the spacing is (0.01872, 0.01872, 0.005).
            #     xResolution = tupleResolution[0]
            #     yResolution = tupleResolution[1]
            #     zResolution = tupleResolution[2]
            # Now, to get the mm image size, we can multiply all x, y, z
            # to get the proper mm size when plotting.

            """
            Load the CSV of the ARA with CCF v3: in order to generate this we use the ARA API.
            We can download a csv using the following URL:
            http://api.brain-map.org/api/v2/data/query.csv?criteria=model::Structure,rma::criteria,[ontology_id$eq1],rma::options[order$eq%27structures.graph_order%27][num_rows$eqall]

            Note the change of ontology_id$eq27 to ontology_id$eq1 to get the brain atlas.
            """
            ccf_txt = 'latest_ccf3_csv.csv'

            ccf = {}
            with open(ccf_txt, 'rU') as csvfile:
                csvreader = csv.reader(csvfile)
                for row in csvreader:
                    # row[0] is ccf atlas index, row[4] is string of full name
                    ccf[row[0]] = row[4];
                    # print row[0]
                    # print row[4]
                    # print ', '.join(row)

            """Save counts for each region into a separate CSV"""
            unique = [];

            for l in thedata:
                unique.append(l[3])

            uniqueNP = np.asarray(unique)
            allUnique = np.unique(uniqueNP)
            numRegionsA = len(allUnique)

            """
                   First we download annotation ontology from Allen Brain Atlas API.
                   It returns a JSON tree in which larger parent structures are divided into smaller children regions.
                   For example the "corpus callosum" parent is has children "corpus callosum, anterior forceps", "genu of corpus callosum", "corpus callosum, body", etc
                   """

            url = "http://api.brain-map.org/api/v2/structure_graph_download/1.json"
            jsonRaw = requests.get(url).content
            jsonDict = json.loads(jsonRaw)

            """
            Next we collect the names and ids of all of the regions.
            Since our json data is a tree we can walk through it in arecursive manner.
            Thus starting from the root...
            """
            root = jsonDict['msg'][0]
            """
            ...we define a recursive function ...
            """

            leafList = []

            def getChildrenNames(parent, childrenNames={}):
                if len(parent['children']) == 0:
                    leafList.append(parent['id'])

                for childIndex in range(len(parent['children'])):
                    child = parent['children'][childIndex]
                    childrenNames[child['id']] = child['name']

                    childrenNames = getChildrenNames(child, childrenNames)
                return childrenNames

            """
            ... and collect all of the region names in a dictionary with the "id" field as keys.
            """

            regionDict = getChildrenNames(root)

            ## Store most specific data
            specificRegions = [];

            for l in thedata:
                if l[3] in leafList:
                    specificRegions.append(l)

            # Find all unique regions of brightest points (new)
            uniqueFromSpecific = [];

            for l in specificRegions:
                uniqueFromSpecific.append(l[3])

            uniqueSpecificNP = np.asarray(uniqueFromSpecific)
            allUniqueSpecific = np.unique(uniqueSpecificNP)
            numRegionsASpecific = len(allUniqueSpecific)

            #     print "All unique specific region ID's:"
            #     print allUniqueSpecific
            print "Total number of unique ID's:"
            print numRegionsASpecific  ## number of regions

            # Store and count the bright regions in each unique region (new)
            dictNumElementsRegionSpecific = {}
            num_points_by_region_dict = {}

            for i in range(numRegionsASpecific):
                counter = 0;

                for l in specificRegions:
                    if str(l[3]) not in ccf.keys():
                        print l[3];
                    else:
                        if l[3] == allUniqueSpecific[i]:
                            counter = counter + 1;
                            dictNumElementsRegionSpecific[ccf[str(l[3])]] = counter;
                            num_points_by_region_dict[l[3]] = counter

            region_names = dictNumElementsRegionSpecific.keys()
            number_repetitions = dictNumElementsRegionSpecific.values()

            print "Done counting!"

            from itertools import izip

            with open(token + 'specific_counts.csv', 'wb') as write:
                writer = csv.writer(write)
                writer.writerows(izip(region_names, number_repetitions))

            specificRegionsNP = np.asarray(specificRegions)

            region_dict = OrderedDict()

            for l in specificRegionsNP:
                if str(l[3]) in ccf.keys():
                    trace = ccf[str(l[3])]
                    # trace = 'trace' + str(l[3])
                    if trace not in region_dict:
                        region_dict[trace] = np.array([[l[0], l[1], l[2], l[3]]])
                        # print 'yay'
                    else:
                        tmp = np.array([[l[0], l[1], l[2], l[3]]])
                        region_dict[trace] = np.concatenate((region_dict.get(trace, np.zeros((1, 4))), tmp), axis=0)
                        # print 'nay'

            current_palette = sns.color_palette("husl", numRegionsA)
            # print current_palette

            data = []
            for i, key in enumerate(region_dict):
                trace = region_dict[key]
                tmp_col = current_palette[i]
                tmp_col_lit = 'rgb' + str(tmp_col)
                temp = str(np.unique(trace[:, 3])).replace("[", "")
                final = temp.replace("]", "")

                trace_scatter = Scatter3d(
                    x=[x for x in trace[:, 0]],
                    y=[x for x in trace[:, 1]],
                    z=[x for x in trace[:, 2]],

                    mode='markers',
                    name=ccf[final],
                    marker=dict(
                        size=3,
                        color=tmp_col_lit,  # 'purple',                # set color to an array/list of desired values
                        colorscale='Viridis',  # choose a colorscale
                        opacity=0.5
                    )
                )

                data.append(trace_scatter)

            layout = Layout(
                margin=dict(
                    l=0,
                    r=0,
                    b=0,
                    t=0
                ),
                paper_bgcolor='rgb(0,0,0)',
                plot_bgcolor='rgb(0,0,0)'
            )

            fig = Figure(data=data, layout=layout)

            if output_path != None:
                plotly.offline.plot(fig, filename=output_path)

            return fig, num_points_by_region_dict

###  generate_density_graph
We generate a false color "density" estimate for regions and we create a plot that colors the density of the epsilon ball with the a color scheme.  An example for s275 can be seen [here](http://nbviewer.jupyter.org/github/NeuroDataDesign/seelviz/blob/gh-pages/Tony/html/april10/s275_to_ara3_density.html), with the corresponding heatmap [here](http://nbviewer.jupyter.org/github/NeuroDataDesign/seelviz/blob/gh-pages/Tony/html/april10/s275_to_ara3_density_heatmap.html).

* Parameter: graph_path (filepath to the graphml networkX object)
* Parameter: output_path (filepath to which the .html will be saved) 
* Parameter: plot_title (String name to which to save the plot)

        def generate_density_graph(graph_path, output_path=None, plot_title=""):
            """
            Creates a plotly scatterplot of the brain with each node colored according to how many edges it has, 
            and saves if output_path is specified, and saves a heatmap as well.
            :param graph_path: The path to a graphml file.
            :param output_path: The path to save the output plotly html file to.
            :param plot_title: The title of the plot.
            :return: The plotly figure and the heatmap
            """
            sortedList = None
            maxEdges = 0
            scaledEdges = 0
            heatmapbrain = None

            ## This finds the maximum number of edges and the densest node.
            G = nx.read_graphml(graph_path)

            max_edges = 0
            densestNode = ""

            for node in G.nodes():
                num_edges = len(G.edges(node))
                if (num_edges > max_edges):
                    max_edges = num_edges
                    densestNode = node

            x_list = []
            y_list = []
            z_list = []
            color_list = []

            for node in G.nodes():
                coord = ast.literal_eval(G.node[node]['coord'])
                x_list.append(coord[0])
                y_list.append(coord[1])
                z_list.append(coord[2])
                num_edges = len(G.edges(node))
                percentile = float(num_edges) / max_edges
                percentile = round(percentile, 1)
                color_list.append(percentile)

            ## Number of colors is maxEdges
            numColors = max_edges;

            # scaledEdges = [float(numberEdges[i])/float(upperLimit) for i in range(len(numberEdges))]
            #scaledEdges = [float(numberEdges[i])/float(max_edges) for i in range(len(numberEdges))]

            ##Tweak this to change the heat map scaling for the points.  Remove outliers.

            ##Tweak this to change the heat map scaling for the points.  Remove outliers.
            ##False coloration heatmap below.  I've commented it out in this version b/c the rainbows
            ##are difficult to interpret.  I've included a newer red version.

            # Let null values (0.0) have color rgb(0, 0, 0)
            heatMapBrain = [
                # Let null values (0.0) have color rgb(0, 0, 0)
                [0, 'rgb(0, 0, 0)'],  # black

                [0.1, '#7f0000'],
                [0.2, '#7f0000'],

                [0.2, '#b30000'],
                [0.3, '#b30000'],

                [0.3, '#d7301f'],
                [0.4, '#d7301f'],

                [0.4, '#ef6548'],
                [0.5, '#ef6548'],

                [0.5, '#fc8d59'],
                [0.6, '#fc8d59'],

                [0.6, '#fdbb84'],
                [0.7, '#fdbb84'],

                [0.7, '#fdd49e'],
                [0.8, '#fdd49e'],

                [0.8, '#fee8c8'],
                [0.9, '#fee8c8'],

                [0.9, '#fff7ec'],
                [1.0, '#fff7ec']
            ]

            g = G

        #     # grab the node positions from the graphML file
        #     V = nx.number_of_nodes(g)
        #     attributes = nx.get_node_attributes(g, 'coord')
        #     node_positions_3d = pd.DataFrame(columns=['x', 'y', 'z'], index=range(V))
        #     for n in g.nodes_iter():
        #         node_positions_3d.loc[n] = [int((re.findall('\d+', str(attributes[n])))[0]), int((re.findall('\d+', str(attributes[n])))[1]), int((re.findall('\d+', str(attributes[n])))[2])]

            # grab edge endpoints
            edge_x = []
            edge_y = []
            edge_z = []

            for e in g.edges():
                # Changing tuple to list
                source_pos = ast.literal_eval(g.node[e[0]]['coord'])
                target_pos = ast.literal_eval(g.node[e[1]]['coord'])

                edge_x += [source_pos[0], target_pos[0], None]
                edge_y += [source_pos[1], target_pos[1], None]
                edge_z += [source_pos[2], target_pos[2], None]

            # node style
            node_trace = Scatter3d(x=x_list,
                                   y=y_list,
                                   z=z_list,
                                   mode='markers',
                                   # name='regions',
                                   marker=Marker(symbol='dot',
                                                 size=6,
                                                 opacity=0,
                                                 color=color_list,
                                                 colorscale=heatMapBrain),     
                                               # text=[str(r) for r in range(V)],
                                               # text=atlas_data['nodes'],
                                   hoverinfo='text')
            # edge style
            '''edge_trace = Scatter3d(x=edge_x,
                                   y=edge_y,
                                   z=edge_z,
                                   mode='lines',
                                   line=Line(color='cyan', width=1),
                                   hoverinfo='none')'''

            # axis style
            axis = dict(showbackground=False,
                        showline=False,
                        zeroline=False,
                        showgrid=False,
                        showticklabels=False)

            # overall layout
            layout = Layout(title=plot_title,
                            width=800,
                            height=900,
                            showlegend=False,
                            scene=Scene(xaxis=XAxis(axis),
                                        yaxis=YAxis(axis),
                                        zaxis=ZAxis(axis)),
                            margin=Margin(t=50),
                            hovermode='closest',
                            paper_bgcolor='rgba(1,1,1,1)',
                            plot_bgcolor='rgb(1,1,1)')

            data = Data([node_trace])
            fig = Figure(data=data, layout=layout)

            if output_path != None:
                plotly.offline.plot(fig, filename=output_path)

        # Get list of all possible number of edges, in order
        #     setOfAllPossibleNumEdges = set(sortedList)
        #     listOfAllPossibleNumEdges = list(setOfAllPossibleNumEdges)
        #     #listOfAllScaledEdgeValues = [listOfAllPossibleNumEdges[i]/upperLimit for i in range(len(listOfAllPossibleNumEdges))]
        #     listOfAllScaledEdgeValues = [listOfAllPossibleNumEdges[i]/float(maxEdges) for i in range(len(listOfAllPossibleNumEdges))]


            #heatMapBrain

            data = Data([
                Scatter(
                    y=color_list,
                    marker=Marker(
                        size=16,
                        color=color_list,
                        colorbar=ColorBar(
                            title='Colorbar'
                        ),
                        colorscale=heatMapBrain,
                    ),
                    mode='markers')
            ])

            layout = Layout(title='false coloration scheme',
                                width=800,
                                height=900,
                                showlegend=False,
                                margin=Margin(t=50),
                                hovermode='closest',
                                xaxis=dict(
                                    title='Number of Unique Colors',
                                    titlefont=dict(
                                    family='Courier New, monospace',
                                    size=18,
                                    color='#000000')
                                    ),
                                yaxis=dict(
                                    title='Number of Edges',
                                    titlefont=dict(
                                    family='Courier New, monospace',
                                    size=18,
                                    color='#000000')
                                    ),
                                paper_bgcolor='rgba(255,255,255,255)',
                                plot_bgcolor='rgb(255,255,255)')

            mapping = Figure(data=data, layout=layout)
            #iplot(mapping, validate=False)

            if output_path != None:
                plotly.offline.plot(mapping, filename=output_path.split('.')[0] + '_heatmap.html')

            #plotly.offline.plot(mapping, filename = self._token + '/' + self._token + 'heatmap' + '.html')
            return fig, mapping

# Tractography

## Convert nii to TIFF stack

### nii_to_tiff_stack
Converts a nifti .nii file downloaded using Analysis' get methods or saved locally into a TIFF stack across the z-dimension saved in a particular folder.

* Parameter: input_path (Path to the .nii file)
* Parameter: token (Name of token for TIFF stack naming purposes)

        def nii_to_tiff_stack(input_path, token):
            """
            Function loads an nii using SITK, then converts the nii into a folder containing a TIFF stack.
            This function is useful later on for generating the structure tensor.
            :param input_path: Path to .nii file.
            :param token: Name of token.
            """

            image = sitk.ReadImage(input_path);

            planes_number = image.GetSize();
            data = sitk.GetArrayFromImage(image)
            z_dimension = planes_number[2];

            ## if we have (i, j, k), we want (k, j, i)  (converts nibabel format to sitk format)
            ##new_im = aut_1367.swapaxes(0,2) # just swap i and k

            if not os.path.exists(token + "_TIFFs"):
                os.makedirs(token + "_TIFFs");

            plane = 0;

            for plane in range(0, z_dimension):
                output = data[plane, :, :]
                scipy.misc.toimage(output).save(token + "_TIFFs/" + token + "_" + str(plane) + '.tiff')

## Load TIFF stack into a numpy array

### tiff_to_array
Helper function that loads a single TIFF into a numpy array.

* Parameter: folder_path (Path to the folder containing the TIFF stack)
* Parameter: input_path (Name of TIFF to open)
* Return: imarray (numpy representation of TIFF slice)

        def tiff_to_array(folder_path, input_path):
            """
            Function takes a single image (TIFF, or other also works), and returns
            the single image as a numpy array.  Called by tiff_stack_to_array.
            :param input_path: Single image file to open.
            :return: Numpy representation of image.
            """
            # The convert tag makes sure that we're dealing with floats, not uint8
            # This prevents underflow.
            im = Image.open(folder_path + input_path).convert("F")
            # im.show()

            imarray = np.array(im)
            # print(imarray)

            return imarray

### tiff_stack_to_array
Function that loads an entire TIFF stack into a numpy array.

* Parameter: input_path (Path to the folder containing the TIFF stack)
* Return: s (numpy representation of TIFF stack)

        def tiff_stack_to_array(input_path):
            """
            Function takes input_path, which should should lead to a directory.
            Loads all TIFFs in input_path, then generates numpy arrays from the
            TIFF stack by calling tiff_to_array helper function.  Make sure TIFF
            images are ordered in numerical order.
            :param input_path: Folder or directory containing .tiff stack.
            :return: Numpy array of tiff stack.
            """
            im_list = [];
            file_list = [];
            for filename in os.listdir(input_path):
                if filename.endswith(".tiff") or filename.endswith(".tif"):
                    file_list.append(filename);

            sorted_file_list = sorted(file_list);

            for image in sorted_file_list:
                im_arr = tiff_to_array(input_path, image)
                im_list.append(im_arr)

            s = np.stack(im_list, axis=2)
            return s;

### tiff_stack_to_nii
Function that loads an entire TIFF stack and saves it as a numpy array.

* Parameter: input_path (Path to the folder containing the TIFF stack)
* Parameter: filesave (Name to save the nifti stack as)

        def tiff_stack_to_nii(input_path, filesave):
            """
            Function takes input_path, which should should lead to a directory.
            Loads all TIFFs in input_path, then generates numpy arrays from the
            TIFF stack by calling tiff_to_array helper function.  Make sure TIFF
            images are ordered in numerical order.  Then it saves the numpy array
            as a nifti image.
            :param input_path: Folder or directory containing .tiff stack.
            :param filesave: Name to save the nifti stack as
            """
            im_list = [];
            file_list = [];
            for filename in os.listdir(input_path):
                if filename.endswith(".tiff") or filename.endswith(".tif"):
                    file_list.append(filename);
    
            sorted_file_list = sorted(file_list);
    
            for image in sorted_file_list:
                im_arr = tiff_to_array(input_path, filename)
                im_list.append(im_arr)
        
            s = np.stack(im_list, axis=2)
            nifti_data = nib.Nifti1Image(s, affine=np.eye(4));
            nib.save(nifti_data, str(filesave) + '.nii.gz');

## Generate structure tensor

### doggen
Helper function for generating the derivative of Gaussian kernels.

* Parameter: sigma (sigma for use in Gaussian kernel)
* Return:  value (Derivative of Gaussian kernel with dimensions of sigma)

        def doggen(sigma):
            """
            Helper function to generate derivatives of Gaussian kernels, in either 1D, 2D, or 3D.
            Source code in MATLAB obtained from Qiyuan Tian, Stanford University, September 2015
            :param sigma: Sigma for use (see defaults in generate_FSL_structure_tensor)
            :return: Derivative of Gaussian kernel with dimensions of sigma.
            """
            halfsize = np.ceil(3 * np.max(sigma))
            x = range(np.single(-halfsize), np.single(halfsize + 1));  # Python colon is not inclusive at end, while MATLAB is.
            dim = len(sigma);

            if dim == 1:
                X = np.array(x);  # Remember that, by default, numpy arrays are elementwise multiplicative
                X = X.astype(float);
                k = -X * np.exp(-X**2/(2 * sigma**2));

            elif dim == 2:
                [X, Y] = np.meshgrid(x, x);
                X = X.astype(float);
                Y = Y.astype(float);
                k = -X * np.exp(-X**2/(2*sigma[0]^2) * np.exp(-Y**2))

            elif dim == 3:
                [X, Y, Z] = np.meshgrid(x, x, x);
                X = X.transpose(0, 2, 1);  # Obtained through vigorous testing (see below...)
                Y = Y.transpose(2, 0, 1);
                Z = Z.transpose(2, 1, 0);

                X = X.astype(float);
                Y = Y.astype(float);
                Z = Z.astype(float);
                k = -X * np.exp(np.divide(-np.power(X, 2), 2 * np.power(sigma[0], 2))) * np.exp(np.divide(-np.power(Y,2), 2 * np.power(sigma[1],2))) * np.exp(np.divide(-np.power(Z,2), 2 * np.power(sigma[2],2)))

            else:
                print 'Only supports up to 3 dimensions'

            return np.divide(k, np.sum(np.abs(k[:])));

### gaussgen
Helper function to generate Gaussian kernels.

* Parameter: sigma (sigma for use in generating Gaussian kernel)
* Return:  value (Gaussian kernel with dimensions of sigma)  

        def gaussgen(sigma):
            """
            Function to generate Gaussian kernels, in 1D, 2D and 3D.
            Source code in MATLAB obtained from Qiyuan Tian, Stanford University, September 2015
            :param sigma: Sigma for use in generating Gaussian kernel (see defaults in generate_FSL_structure_tensor)
            :return: Gaussian kernel with dimensions of sigma.
            """
            halfsize = np.ceil(3 * max(sigma));
            x = range(np.single(-halfsize), np.single(halfsize + 1));

            dim = len(sigma);

            if dim == 1:
                x = x.astype(float);
                k = np.exp(-x**2 / (2 * sigma^2));

            elif dim == 2:
                [X, Y] = np.meshgrid(x, x);
                X = X.astype(float);
                Y = Y.astype(float);

                k = np.exp(-X**2 / (2 * sigma[0]**2)) * np.exp(-Y**2 / (2 * sigma[1]**2)); 

            elif dim == 3:
                [X, Y, Z] = np.meshgrid(x, x, x);
                X = X.transpose(0, 2, 1);  # Obtained through vigorous testing (see below...)
                Y = Y.transpose(2, 0, 1);
                Z = Z.transpose(2, 1, 0);

                X = X.astype(float);
                Y = Y.astype(float);
                Z = Z.astype(float);
                k = np.exp(-X**2 / (2 * sigma[0]**2)) * np.exp(-Y**2 / (2 * sigma[1]**2)) * np.exp(-Z**2 / (2 * sigma[2]**2));

            else:
                print 'Only supports up to dimension 3'

            return np.divide(k, np.sum(np.abs(k)));

### generate_FSL_structure_tensor
Generates the FSL format structure tensor for use in visualizing fibers and tractography.  The main pipeline from their MATLAB scripts can be obtained [here](http://capture-clarity.org/clarity-based-tractography/).

* Parameter: img_data (numpy array from TIFF_stack_to_array)  
* Parameter: filename (output filename for saving results)
* Parameter: dogsigmaArr (list containing all dogsigma values to iterate over)  
* Parameter: gausigmaArr (list containing all gausigma values to iterate over)  
* Parameter: angleArr (list containing all angle values to iterate over)
* Return:  tensorfsl (numpy image array containing tensor in FSL format)

        def generate_FSL_and_DTK_structure_tensor(img_data, filename, dogsigmaArr=[1], gausigmaArr=[2.3], angleArr=[25]):
            """
            Function takes a numpy array (from TIFF_stack_to_array) and saves output
            FSL/DTK structure tensors as filename string. Allows inputting alternate dogsigmaArr,
            gausigmaArr, angleArr, although defaults to currently to parameters from MATLAB script.
            Also returns tensorfsl / tensorDTK (the tensor fsl/DTK structure) image numpy arrays.
            ## Parameters (the script loops through all parameters and saves each result automatically)
            # dogsigmaArr = [1]; Sigma values for derivative of gaussian filter, recommended value: 0.6 - 1.3 (based on actual data)
            # gausigmaArr = [2.3]; Sigma values for gaussian filter, recommended value: 1.3 - 2.3 (based on actual data)
            # angleArr = [25]; Angle thresholds for fiber tracking, recommended value: 20 - 30.
            Follows code from MATLAB CAPTURE scripts.
            :param img_data: Numpy array of image, typically from tiff_stack_to_array called on a directory of TIFFs.
            :param filename: Name to save the FSL structure tensor as.
            :param dogsigmaArr: Sigma values for derivative of Gaussian filter, with recommended values between 0.6 - 1.3.
            :param gausigmaArr: Sigma values for Gaussian filter, with recommended values between 1.3 - 2.3. (?)
            :param angleArr: Angle threshold for fiber tracking, with recommended values between 20 - 30. (?)
            :return tensorfsl: TensorFSL format of structure tensor (upper triangular matrix)
            :return tensordtk: TensorDTK format of structure tensor (upper triangular matrix)
            """
    
            # Helper function similar to MATLAB
            def cropvol(vol, sz):
                print np.size(vol);
                vol[0:sz, :, :, :] = 0;
                vol[-1-sz+1:-1, :, :, :] = 0;

                vol[:, 0:sz, :, :] = 0;
                vol[:, -1-sz+1:-1, :, :] = 0;

                vol[:, :, 0:sz, :] = 0;
                vol[:, :, -1-sz+1:-1, :] = 0;
                return vol;
    
            for ii in range(len(dogsigmaArr)):
                dogsigma = dogsigmaArr[ii];
                print "Start DoG Sigma on " + str(dogsigma);

                # Generate dog kernels
                dogkercc = doggen([dogsigma, dogsigma, dogsigma]);
                dogkercc.astype('float32');
                dogkercc = np.transpose(dogkercc, (0, 2, 1));  # annoying

                #print dogkercc.shape;
                #print dogkercc[:, :, 0];

                dogkerrr = np.transpose(dogkercc, (1, 0, 2));

                #print dogkerrr[:, :, 0];
                dogkerzz = np.transpose(dogkercc, (0, 2, 1));

                #print dogkerzz[:, :, 0];

                for jj in range(len(gausigmaArr)):
                    gausigma = gausigmaArr[jj];

                    print "Start Gauss Sigma with gausigma = " + str(gausigma);

                    print "Generating Gaussian kernel..."
                    gaussker = np.single(gaussgen([gausigma, gausigma, gausigma]));

                    # Generate half size kernel
                    halfsz = (max(len(dogkercc), len(gaussker)) + 1) / 2;

                    # Compute gradients
                    grr = signal.convolve((img_data).astype('float64'), dogkerrr.astype('float64'), 'same');
                    grr.astype('float64');

                    #print grr[:, :, 0];

                    gcc = signal.convolve(img_data.astype('float64'), dogkercc.astype('float64'), 'same');
                    gcc.astype('float64');

                    #print gcc[:, :, 0];

                    gzz = signal.convolve(img_data.astype('float64'), dogkerzz.astype('float64'), 'same');
                    gzz.astype('float64');

                    #print gzz[:, :, 0];

                    # Compute gradient products
                    gprrrr = np.multiply(grr.astype('float64'), grr.astype('float64'));

                    #print gprrrr[:, :, 0];

                    gprrcc = np.multiply(grr.astype('float64'), gcc.astype('float64'));

                    #print gprrcc[:, :, 0];

                    gprrzz = np.multiply(grr.astype('float64'), gzz.astype('float64'));

                    #print gprrzz[:, :, 0]

                    gpcccc = np.multiply(gcc.astype('float64'), gcc.astype('float64'));
                    gpcczz = np.multiply(gcc.astype('float64'), gzz.astype('float64'));
                    gpzzzz = np.multiply(gzz.astype('float64'), gzz.astype('float64'));

                    # Compute gradient amplitudes
                    # print ga.dtype;
                    ga = np.sqrt(gprrrr + gpcccc + gpzzzz);

                    #print ga[:, :, 0];

                    #print "GA SHAPE:"
                    #print ga.shape;

                    # Convert numpy ndarray object to Nifti data type
                    gradient_amplitudes_data = nib.Nifti1Image(ga, affine=np.eye(4));

                    # Save gradient amplitudes image 
                    nib.save(gradient_amplitudes_data, 'gradient_amplitudes.nii.gz');

                    # Compute gradient vectors
                    gv = np.concatenate((grr[..., np.newaxis], gcc[..., np.newaxis], gzz[..., np.newaxis]), axis = 3);

                    #print gv[:, :, 0, 0];

                    gv = np.divide(gv, np.tile(ga[..., None], [1, 1, 1, 3]));
                    #print gv[:, :, 0, 1];

                    #print "GV SHAPE:"
                    #print gv.shape;

                    # Convert numpy ndarray object to Nifti data type
                    gradient_vectors_data = nib.Nifti1Image(gv, affine=np.eye(4));

                    # Save gradient vectors
                    nib.save(gradient_vectors_data, 'gradient_vectors.nii.gz');

                    #print gaussker[:, :, 0];

                    print "Blurring gradient products..."
                    gprrrrgauss = signal.convolve(gprrrr.astype('float64'), gaussker.astype('float64'), "same");

                    #print gprrrrgauss[:, :, 0];

                    gprrccgauss = signal.convolve(gprrcc.astype('float64'), gaussker.astype('float64'), "same");

                    #print gprrccgauss[:, :, 0];

                    gprrzzgauss = signal.convolve(gprrzz.astype('float64'), gaussker.astype('float64'), "same");
                    gpccccgauss = signal.convolve(gpcccc.astype('float64'), gaussker.astype('float64'), "same");
                    gpcczzgauss = signal.convolve(gpcczz.astype('float64'), gaussker.astype('float64'), "same");
                    gpzzzzgauss = signal.convolve(gpzzzz.astype('float64'), gaussker.astype('float64'), "same");

                    print "Saving a copy for this Gaussian sigma..."
                    tensorfsl = np.concatenate((gprrrrgauss[..., np.newaxis], gprrccgauss[..., np.newaxis], gprrzzgauss[..., np.newaxis], gpccccgauss[..., np.newaxis], gpcczzgauss[..., np.newaxis], gpzzzzgauss[..., np.newaxis]), axis = 3);
            
                    tensordtk = np.concatenate((gprrrrgauss[..., np.newaxis], gprrccgauss[..., np.newaxis], gpccccgauss[..., np.newaxis], gprrzzgauss[..., np.newaxis], gpcczzgauss[..., np.newaxis], gpzzzzgauss[..., np.newaxis]), axis = 3);

                     # Convert numpy ndarray object to Nifti data type
                    tensor_fsl_data = nib.Nifti1Image(cropvol(tensorfsl, halfsz), affine=np.eye(4));
                    tensor_dtk_data = nib.Nifti1Image(cropvol(tensordtk, halfsz), affine=np.eye(4));

                    nib.save(tensor_fsl_data, str(filename) + "dogsigma_" + str(dogsigma) + "gausigma_" + str(gausigma) + 'tensorfsl.nii.gz');
                    nib.save(tensor_dtk_data, str(filename) + "dogsigma_" + str(dogsigma) + "gausigma_" + str(gausigma) + 'tensordtk.nii.gz');

            print 'Completed computing structure tensor on ' + str(filename) + '!'
            return tensorfsl, tensordtk