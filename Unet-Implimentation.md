## Unet Model
<img src="https://github.com/dsp-uga/Elders/blob/master/media/u-net-architecture.png" width='500'>

Above architecture was used to create Unet model in keras framework.

## Our pipeline:
We used the trick given in example.py file of the sample dataset to add all the images together to create one single image. We also added all the regions from regions.json to create one single mask image.

We ran this for just two datasets to visualize these two images. The jupyter notebook can be found [here](https://github.com/dsp-uga/Elders/blob/master/notebooks/PreProcessing.ipynb).

The resultant two dataset spitted out below two images:
<img src="https://github.com/dsp-uga/Elders/blob/master/media/preprocess_result.png" width='500'>

The two rows indicate two different dataset, left image indicate the combined image of entire time-series sample and right image indicate the combined image of masked regions.

The left image was used as input numpy array and right one was used as labels numpy array and was fed to the Unet model. This model was compiled and will be trained on all 19 training datasets.

Similar pre-processing can be done to testing samples as well and of course we will not get the masked region single image because that should be our prediction.

Once predicted, we can visualize it in matlibplot. The module to extract ROIs from this prediction and convert them to json remains unfinished for time being and will be created later.

## References
* Computer Vision Group, University of Freiburg [link](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/)s