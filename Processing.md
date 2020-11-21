This is the most straightforward step of this process. We take the outputs generated from the prior preprocessing step (NumPy arrays) and process them through the model.

### Files discussed on this page
1. [01_Interface.ipynb](https://github.com/L4TTiCe/SAR2SAR/blob/master/01_Interface.ipynb)
2. [main.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/main.py)
3. [b01_run.bat](https://github.com/L4TTiCe/SAR2SAR/blob/master/b01_run.bat)
4. [s01_run.sh](https://github.com/L4TTiCe/SAR2SAR/blob/master/s01_run.sh)

## 01_Interface.ipynb
This Notebook is a placeholder Notebook, that has its actual implementation tucked away in 'main.py', and calls the file with its required parameters to process the NumPy arrays as input.

## main.py
This file has the following parameters:
* **use_gpu**: This specifies if the model is to be run using GPU acceleration, default is 1. Setting this to 0 will disable GPU acceleration, and will make this process considerable longer, and is not recommended.
* **out_dir**: This parameter specifies the path where the files generated will be placed. 
* **input_data**: This parameter specifies the path to where the NumPy files generated in the [Preprocessing](https://github.com/L4TTiCe/SAR2SAR/wiki/Preprocessing) step are located.
* **stride_size**: This defines the stride size if the Image size exceeds 264. A stride size of 1 will produce the best results, but is also computationally intensive and will cause longer processing times (depending on the size of the input image). 
* **save_npy**: If True, dumps the NumPy Arrays of the noisy and denoised Images, which can be used for further processing. Defaults to False.
* (optional) **single**: Path to where the file to be preprocessed is.
> The single parameter is to be used to specify the path to the file that needs to be processed instead of a directory and can be used to preprocess a single file.

## Scripts
This [batch file](https://github.com/L4TTiCe/SAR2SAR/blob/master/b01_run.bat) and the [Bash script](https://github.com/L4TTiCe/SAR2SAR/blob/master/s01_run.sh), call the 'main.py' file with the parameters '--stride_size=16 --use_gpu=1 --out_dir="$PWD/output" --input_data="$PWD/data" --save_npy='True''

> Note: To ensure the proper working of scripts and batch files, ensure that the project structure is maintained, as the scripts and batch files make a lot of assumptions on where the required files are located and tend to use the 'default' values. In this case, it is assumed that the Images to be preprocessed under the 'input_img' directory, and the NumPy array(outputs) are to be dumped to the 'data' directory.

## About the Model
![summary_SAR2SAR](https://github.com/emanueledalsasso/SAR2SAR/raw/master/img/summary.png)
To know more about the model, check out the author's official repo, [@emanueledalsasso/SAR2SAR](https://github.com/emanueledalsasso/SAR2SAR)

### Resources
- [Paper (ArXiv)](https://arxiv.org/abs/2006.15037)
The material is made available under the **GNU General Public License v3.0**: Copyright 2020, Emanuele Dalsasso, Loïc Denis, Florence Tupin, of LTCI research lab - Télécom ParisTech, an Institut Mines Télécom school.
All rights reserved.

To cite the article:

    @article{dalsasso2020sar2sar,
        title={{SAR2SAR}: a self-supervised despeckling algorithm for {SAR} images},
        author={Emanuele Dalsasso and Loïc Denis and Florence Tupin},
        journal={arXiv preprint arXiv:2006.15037},
        year={2020}
    }