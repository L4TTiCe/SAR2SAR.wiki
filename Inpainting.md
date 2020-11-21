If the model's speckle parameters under [utils.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/utils.py) haven't been properly defined, It is possible that white dots(image artifacts) have been scattered all over the output image. While the optimal solution would be to define the 'PARAMETERS OF SPECKLE AND NORMALIZATION FACTOR' under [utils.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/utils.py) if a different remedy is required, inpainting can be employed.

### Files discussed on this page
1. [mask_generator.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/mask_generator.py)

### About the process
If the artifacts have rendered the output image unusable due to white dots scattered everywhere, Inpainting can be employed to will in the white spots with the help of contextual information from surrounding pixels. In that case, a 3 step process is followed to arrive at the final inpainted image.

1. **Mask generation**: In this step, a mask that includes all the white spots, or places where the inpainting algorithm/filter needs to be applied is isolated. This is done by applying 'Fast Fourier Transformation' on the image or FFT, and selecting all but the first 100x100 (low) frequencies. This is then thresholded to get a binary image, which is then dumped as the 'mask' for the image.

2. **Dilation of mask**: Since the mask generated will be too accurate, to improve the image quality, and to cover the fringes of the spots, we dilate the mask to widen it to cover the fringes.

3. **Inpainting**: In this step, we inpaint the masked areas, using any inpainting algorithms, here a basic kernel is used to infer the masked pixel from surrounding pixels.

## mask_generator.py
* **img_dir**: Path to the directory with Images whose masks need to be generated. (Default Value: '_output/denoised_')
* **mask_data**: Path to where the generated masks will be dumped. (Default Value: '_output/mask_data_')
* (optional) **single**: Path to where the file to be masked is.
> The single parameter is to be used to specify the path to the file that needs to be processed instead of a directory and can be used to generate a mask for a single file.
