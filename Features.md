What can you do with the package labels_manager: access all the functions stored in tools, programmed to work with numpy array, using the facade manager that works with paths to nifti images. 
Tools consists of simple manipulations of labels, mainly based on [NiftySeg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftySeg_install) and [NiftyReg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg_install).
The visualisation software preferred is [ITK-snap](http://www.itksnap.org/pmwiki/pmwiki.php?n=Downloads.SNAP3).

Examples of tools are divided in:
* Cutter: cut each timepoint of a 4d volumes with the same 3d mask
* Merger: to stack images an to merge labels stored in a 4d volume to a 3d one.
* Splitter: opposite direction as merger.
* Relabeller: change the values of the labels according to given permutation or labels lists.
* Symmetriser: symmetrise a segmentation from one side to the anatomical image to the other, by flipping or with rigid or affine registration to compensate for asymmetries.
* Measurements: compute distances between patches (generated with morphological tools).
 Compute the centroid of each label of a segmentation, compute linear measurements, compute volumetric measurements.

The dev branch is devoted to prototyping algorithms and for benchmarking respect to the state of the art segmentation algorithms (NiftySeg).
It currently contains some early developments of label fusion algorithms.