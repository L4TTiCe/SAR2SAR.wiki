This page deals with computing relevant metrics for the source and processed images.

### Files discussed on this page
1. [metrics.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/metrics.py)
2. [04_Metrics.ipynb](https://github.com/L4TTiCe/SAR2SAR/blob/master/04_Metrics.ipynb)

### Metrics Used

Some of the metrics defined in [metrics.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/metrics.py) are as follows.

#### Speckle Suppression Index (SSI)
Speckle Suppression index measures the strength of speckle-noise within the image and is defined as the coefficient of variation of the filtered image which is normalized by the coefficient of variation of the noisy image. It is given by the following equation. 

#### Equivalent Number of Looks (ENL)
The equivalent number of looks is calculated from the square of the ratio of the mean of the image to the variance of the image. A higher value of ENL indicates better performance of filters. It should be as high as possible. It is given by the following equation. 

#### Speckle Suppression and Mean Preservation Index (SMPI)
SSI and ENL are not useful quality metrics if the filter overestimates the mean value. Speckle suppression and Mean Preservation Index was proposed to overcome this limitation. It is given by the following equation. 




