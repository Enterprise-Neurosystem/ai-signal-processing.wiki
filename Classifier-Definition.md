# Classifier/Models

A model/classifier is made up of the following:

1. Scaling of PCM data segment (1..N seconds) into doubles in range [-1,1]
1. Optional data augmentation to produce acoustic variants (pitch, noise, etc) during training only
1. Feature/Spectogram Extractor, consisting of the following:
    1. Sub-windows size and hop sizes are defined to extract sub-windows. 
    1. A feature extractor (MFCC, MFFB, LogMel, FFT, etc) is applied to each sub-window.  The collection of features computed
    across all sub-windows produces a spectogram (aka featuregram).  Generally, the x-axis is time and the y-axis is the feature's dimension (e.g., frequency).
    1. Feature Processor (Normalize, velocity, acceleration, etc) can further manipulate the full featuregram. This is optional.
1. An algorithm learns on pipelined labeled featuregrams. Classification determines label(s) for unlabeled featuregrams. 

<p align="center">
<img src="images/FeatureExtractionDetail.JPG"  width="100%"/>
</p> 


If defining your own classifiers (e.g., with JavaScript, see [details](Java-Script-Models) then it is helpful to be familiar with the [Java interfaces/classes](https://pages.github.ibm.com/IoT-Sound/iot-sound/) associated with these
components as follows:

1. IDataWindow and ILabeledDataWindow - holds the the time series segment (e.g., sound, vibration) and labels in the case of the latter.
1. IDataWindowTransform  - applies transformations to an IDataWindow to produce
1. IFeatureGramExtractor (FeatureGramExtractor)
    1. IFeatureExtractor - various types exist, including FFT, MFCC, MFFB, LogMel and more
    1. IFeatureProcessor - one primary implementation allows computation of derivatives across time 
      (velocity and/or acceleration) over the spectrogram.
1. IClassifier - defines an algorithm that can be trained and provide classification.

Next, use the links below to get further details:

   * [Features](Features)
   * [Feature Processors](FeatureProcessors)
   * [Algorithms](Algorithms)