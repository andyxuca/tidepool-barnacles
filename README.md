# Barnacle Vision

Code for the model can be found in Tide_Pool_Barnacle_Model_Revised.ipynb.

Architecture is as follows:
    Input image -> Meta's Segment Anything (SAM) -> Remove overlapping masks -> Check masks for circularity -> Output centers of masks 
