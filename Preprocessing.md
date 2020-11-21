# Preprocessing
In this part of the Wiki, the various files that work on the preprocessing steps of the model are to be expanded upon.

By the end of this step, we would have generated workable inputs for the model, in the form of NumPy array representation of the SAR Image.

### Files discussed on this page
1. [00_GDAL.ipynb](https://github.com/L4TTiCe/SAR2SAR/blob/master/00_GDAL.ipynb)
2. [00_Preprocessing.ipynb](https://github.com/L4TTiCe/SAR2SAR/blob/master/00_Preprocessing.ipynb)
3. [preprocess.py](https://github.com/L4TTiCe/SAR2SAR/blob/master/preprocess.py)
4. [b00_preprocess.bat](https://github.com/L4TTiCe/SAR2SAR/blob/master/b00_preprocess.bat)
5. [s00_preprocess.sh](https://github.com/L4TTiCe/SAR2SAR/blob/master/s00_preprocess.sh)

### Difference between the Notebooks '00_GDAL.ipynb' and '00_Preprocessing.ipynb'
The SAR2SAR model takes a NumPy array as input, and as such, any other types of inputs, have to be converted into a simple (MxN) NumPy array. The 00_GDAL.ipynb Notebook can be used to import ENVI based files and export them as NumPy array and relies on the GDAL or the 'OSGeo' library for its functioning. On the other hand, 00_Preprocessing.ipynb calls the 'preprocess.py', to convert any Images into NumPy arrays.

## 00_GDAL.ipynb
This is a simple Notebook, which reads the file path(to the GDAL compatible Image) specified and dumps the NumPy Array into the 'outfile_path'. By default, the Notebook points to the 'data' directory in the project's root directory, where the NumPy arrays are expected by various batch files and bash scripts in this project.

## 00_Preprocessing.ipynb
This Notebook is a placeholder Notebook, that has its actual implementation tucked away in 'preprocess.py', and calls the file with its required parameters to preprocess images as input.

## preprocess.py
This file has the following parameters:
* **img_dir**: Path to the directory with Images that need to be preprocessed. (Default Value: _input_img_)
* **data_dir**: Path to where the processed NumPy arrays will be dumped. (Default Value: _data_)
* (optional) **single**: Path to where the file to be preprocessed is.
> The single parameter is to be used to specify the path to the file that needs to be processed instead of a directory and can be used to preprocess a single file.

## Scripts
This [batch file](https://github.com/L4TTiCe/SAR2SAR/blob/master/b00_preprocess.bat) and the [Bash script](https://github.com/L4TTiCe/SAR2SAR/blob/master/s00_preprocess.sh), call the 'preprocess.py' file with the parameters ' --test_data="$PWD/data" --img_dir="$PWD/input_img" '

> Note: To ensure the proper working of scripts and batch files, ensure that the project structure is maintained, as the scripts and batch files make a lot of assumptions on where the required files are located and tend to use the 'default' values. In this case, it is assumed that the Images to be preprocessed on under the 'input_img' directory, and the NumPy array(outputs) are to be dumped to the 'data' directory.
