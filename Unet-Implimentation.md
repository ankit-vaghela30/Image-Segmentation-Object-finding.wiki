## Unet Model
<img src="https://github.com/dsp-uga/Elders/blob/master/media/u-net-architecture.png" width='500'>

Above architecture was used to create Unet model in keras framework.

## Our pipeline:
We used the trick given in example.py file of the sample dataset to add all the images together to create one single image. We also added all the regions from regions.json to create one single mask image.

We ran this for just two datasets to visualize these two images. The jupyter notebook can be found [here](https://github.com/dsp-uga/Elders/blob/master/notebooks/PreProcessing.ipynb).

The resultant two dataset spitted out below two images:
<img src="https://github.com/dsp-uga/Elders/blob/master/media/preprocess_result.png" width='500'>

## References
* Computer Vision Group, University of Freiburg [link](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/)