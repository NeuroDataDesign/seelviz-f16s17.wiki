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

## Functions for downloading images from the NeuroData servers

### get_raw_brain  
* Parameter: inToken (String representation of a raw brain on NeuroData's servers)  
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: resolution (Resolution to download brain, defaults to 5)  
* Parameter: save (Boolean on whether to save a local copy of the image, defaults to False)  
* Parameter: output_path (String representation to output path for where to save file if save = True)  
* Return: inImg (The brain of interest as an sitk image)

        def get_raw_brain(inToken, cert_path, resolution=5, save=False, output_path=None):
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
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: save (Boolean on whether to save a local copy of the image, defaults to False)  
* Parameter: output_path (String representation to output path for where to save file if save = True)  
* Return: refImg (The atlas average channel as an sitk image)

        def get_atlas(cert_path, save=False, output_path=None):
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
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Parameter: save (Boolean on whether to save a local copy of the image, defaults to False)  
* Parameter: output_path (String representation to output path for where to save file if save = True)  
* Return: refImg (The atlas annotation channel as an sitk image)

        def get_atlas_annotate(cert_path, save=False, output_path=None):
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
* Parameter: token (String representation of a **registered brain** on NeuroData's servers)  
* Parameter: cert_path (String representation of filepath to .pem certificate for accessing NeuroData's servers)  
* Return: download (The downloaded registered brain as an sitk image)


        def get_registered(token, cert_path):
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

##  Function for LDDMM registration (see Jupyter example [here](https://github.com/neurodata/ndreg/blob/master/doc/s275_Registration.ipynb))

### register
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

***  downsample  
* Parameter: im (Numpy array representing brain after im_clahe, or can be loaded from .nii)  
* Parameter: num_points (Number of final "brightest points" maximum to consider in the later CSVs).
* Return: points (numpy array with x, y, z, regionID).

        def downsample(im, num_points=10000):
            """
            Function to extract points data from a np array representing a brain (i.e. an object loaded
            from a .nii file).
            :param im: The image array.
            :param num_points: The desired number of points to be downsampled to.
            :param optimize:
            :return: The bright points in a np array.
            """
            # obtaining threshold
            percentile = 0.4
            (values, bins) = np.histogram(im, bins=1000)
            cumValues = np.cumsum(values).astype(float)
            cumValues = (cumValues - cumValues.min()) / cumValues.ptp()

            maxIndex = np.argmax(cumValues > percentile) - 1
            threshold = bins[maxIndex]
            print(threshold)

            total = im.shape[0] * im.shape[1] * im.shape[2]
            #     print("Coverting to points...\ntoken=%s\ntotal=%d\nmax=%f\nthreshold=%f\nnum_points=%d" \
            #           %(self._token,total,self._max,threshold,num_points))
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

            if fraction < 1.0:
                # np.random.random returns random floats in the half-open interval [0.0, 1.0)
                filt = np.random.random(size=l) < fraction
                print('v.shape:')
                print(l)
                #         print('x.size before downsample: %d' % x.size)
                #         print('y.size before downsample: %d' % y.size)
                #         print('z.size before downsample: %d' % z.size)
                print('v.size before downsample: %d' % v.size)
                x = x[filt]
                y = y[filt]
                z = z[filt]
                v = v[filt]
                #         print('x.size after downsample: %d' % x.size)
                #         print('y.size after downsample: %d' % y.size)
                #         print('z.size after downsample: %d' % z.size)
                print('v.size after downsample: %d' % v.size)
            points = np.vstack([x, y, z, v])
            points = np.transpose(points)
            print("Output num points: %d" % (points.shape[0]))
            print("Finished")
            return points