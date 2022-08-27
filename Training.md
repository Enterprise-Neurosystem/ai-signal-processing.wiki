## Training Models 
Once you have an initial set of labeled data and decided on the desired model (see [Evaluation](Evaluation)), you are ready
to train the model.  Training is similar to model evaluation, but trains on all the data (not K-1 folds) and allows you
to store the trained model in the file system for later use by the [classify](classify) tool.

## Example

Starting with our sample data set,
```
sound-info -sounds metadata.csv -clipLen 250 -pad duplicate
Loading aisp properties from file:/c:/dev/aisp/aisp.properties


Loading sounds from [metadata.csv]
Sounds will be clipped every 250 msec into 250 msec clips (padding=DuplicatePad)
Total: 395 samples, 1 label(s), 00:01:38.750 hr:min:sec
Label: class, 395 samples, 3 value(s), 00:01:38.750 hr:min:sec
  Value: ambient, 288 samples, 00:01:12.000 hr:min:sec
  Value: click, 24 samples, 00:00:6.000 hr:min:sec
  Value: voice, 83 samples, 00:00:20.750 hr:min:sec 
```
When training, it is generally desirable to balance the data (that is, the same number of samples for each label value).  This
can be achieved with the -balance-with option to the [train](train) tool.  So to train out model,

We can use the -balance-with option to balance the data for training our customized JavaScript-defined model in mylpknn.js,
```bash
train -model mylpknn.js -sounds metadata.csv -clipLen 250 -pad duplicate -label class \
      -output mylpknn.cfr -balance-with up
Loading aisp properties from file:/c:/dev/aisp/aisp.properties


Warning: Nashorn engine is planned to be removed from a future JDK release
Loading sounds from [metadata.csv]
Sounds will be clipped every 250 msec into 250 msec clips (padding=DuplicatePad)
Balancing training data using up sampling.
Training local model on label class
Training using classifier LpDistanceMergeKNNClassifier[primaryTrainingLabel=null, trainingWindowTransform=null, featureGramDescriptors=[FeatureGramDescriptor [windowSizeMsec=40, windowShiftMsec=20, extractor=LogMelFeatureExtractor [numBands=128, minFreq=20, maxFreq=20000, normalize=false, useLog=true, targetSamplingRate=44100.0, maxFinalCoefficients=0], processor=null]], classifier=null, nnFunc=LpDistanceMergeKNNFunc [p=0.5, normalizeWhenMerging=false], stdDevFactor=3.0, maxDistAmplifyFactor=1.0, lowerBoundDelta=0.0, dataSummary=BaseKNNDataSummary [distFunc=LpDistanceMergeKNNFunc [p=0.5, normalizeWhenMerging=false], lowerBoundDelta=0.0, maxDistBetweenSameLabel=0.0]]
Training sounds: Total: 864 samples, 1 label(s), 00:03:36.000 hr:min:sec
Label: class, 864 samples, 3 value(s), 00:03:36.000 hr:min:sec
  Value: ambient, 288 samples, 00:01:12.000 hr:min:sec
  Value: click, 288 samples, 00:01:12.000 hr:min:sec
  Value: voice, 288 samples, 00:01:12.000 hr:min:sec
Trained classifier: LpDistanceMergeKNNClassifier
Completed model training in 1.045 seconds, 0.48379629629629634% of training data
Wrote trained classifier to file mylpknn.cfr
```
We have trained the model on balanced data and placed into the file mylpknn.cfr.