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