
Main features of the code are:

1) Check if there are missing labels and returns the number of connected components per label.

2) Get the stacks of 4d images so that they are predisposed for label fusion algorithms (with niftySeg and others)
    
3) Quickly manipulate the components of the header, applying rotations respect to the center of the image or the origin, change the datatype or the translational part.
    
4) Normalise the intensities of an image given the values below a list of labels of a segmentation, getting the contour of a segmentation, and produce graftings between segmentations.

5) Relabel a segmentation given the list of old and the corresponding new labels, permute labels according to a given permutation, keep only one label and assign all the others the same value,
get the probabilistic prior from a stack of segmentations.

6) Clean a segmentation leaving only a pre-defined number of connected components for each label and merging the extra components with the closest label.

7) Compute volumes and distances between segmentations, such as the dice score, covariance distance, Hausdorff distance and normalised symmetric contour distance.

8) Manipulate the shape of the volume of an image, extending a slice an new dimension, splitting the labels in a 4d image and merge it back, and cut each slice
of a 4d volume for a given 3d binary compatible segmentation.

9) Symmetrize a segmentation according to an axis (with and without registration based on an underpinning anatomy).

10) Create a simple phantom to test label fusion algorithms.

11) Visualise a 3D or 4D array from an Ipython session directly with ITK-snap