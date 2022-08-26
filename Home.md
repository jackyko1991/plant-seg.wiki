## PlantSeg introduction
PlantSeg is a tool for 3D and 2D segmentation. The methods used are very generic and can be used 
for any type of instance segmentation workflow, but they are tuned towards cell segmentation in plant tissue.
 The tools is fundamentally composed of two main steps. 

![alt text](https://github.com/hci-unihd/plant-seg/blob/master/Documentation-GUI/images/main_figure.png)

* ***Cell boundary predictions***: Where a convolutional neural network is used to extract a 
voxel wise boundary classification. The neural network is capable of filtering out very different types/intensity of 
noise, homogenising the signal strength and fixing imaging defect (such as missing/blurred cell boundaries).

* ***Cell Segmentation as graph partitioning***: The output of the fist step can be used directly for automated 
segmentation. We implemented 4 different algorithms for segmentation, each with peculiar features.
 This type of approach is especially well suited for segmentation of densely packed cell.

For a complete description of the methods used please check out our 
[manuscript](https://elifesciences.org/articles/57613). 