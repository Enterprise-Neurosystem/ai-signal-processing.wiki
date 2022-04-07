# AISP Configuration Properties
The core library uses a number of Java system properties to modify behavior.  Mostly these 
would not need to be modified, but in some cases (i.e. OOM exception), they may need 
to be. These properties are referred to as _AISP_ properties because in addition
to setting them as system properties using -D options to the JVM, their values can
be defined in a caa.properties file available in the AISP_HOME or current directory.

### Feature Extraction 

* **`data.processor.cache.enabled`** - controls whether or not results produced by `AbstractCachingWindowProcessor` and 
`AbstractCachingMultiFeatureProcessor `and their sub-classes (primarily feature extractors) 
cache the results of their computations in a global memory-based cache. 
This is important to cache the results of individual feature computations, for example.  
This should generally be set to true all the time in order to improve performance and avoid re-computation of features.  
Default is true.

* **`feature.extraction.batched.threads`** - controls the number of threads used to compute 
the feature grams in a batch of data windows (see also `feature.iterable.batch_size`
This would normally be the number of available processors on the machine, but in some 
cases of large numbers of processors (i.e. Power with 160 processors), the JVM has 
encountered OOM exceptions.  
Feature gram extraction on a window is already parallel and so parallelism within
the batch is less important.   If you are receiving OOM exceptions you can either
reduce this value (1 in the extreme) or use the JVM's -Xss option to reduce the per thread stack size.
Default is 8.

* **`feature.extraction.number_of_threads`** - deprecated in favor of `feature.extraction.batched.threads`.

* **`feature.fft.max_peak_to_noise_floor_ratio`** -
Specifies the maximum peak to noise floor ratio of FFT power coefficients.
Any coefficient that is too small such that the ratio of the peak value to the value of the coefficient exceeds the maximum will be rounded up to satisfy the maximum ratio.
This prevents the classifiers from capturing the noise floor difference of different training samples, which could have an impact with different bits per sample and different sampling rates.
The value set must be the same for training and classification.
 Default is 1000000.

* **`feature.fft.max_sampling_rate`** -
Defines the default target sampling rate used in FFT computation if not defined in feature extractors using FFT (MFCC, MFFB, FFT, etc). 
If not defined by the feature extractor or other caller, the `ExtendedFFT `class will re-sample, if needed, to this default rate.
The value set must be the same for training and classification.
Default is 44100.

* **`feature.fft.pad_to_power_of_two`** - effectively controls whether data on which FFTs 
are computed will be padded to power of 2.  In this case, Apache Math library is used
to compute the FFT. 
The value set must be the same for training and classification.
Default is true.

* **`feature.gram.pipeline.caching.enabled`** - dis/enables caching of intermediate results when computing spectrograms.
This is generally useful when intermediates are common across model trainings.  This is especially the
case for ensemble, multi-label, and two-phase but may be important in other use cases.
Default is true.

* **`feature.gram.pipeline.numlocks`** - used by the `FeatureGramExtractor `to define 
a set of locks that are used to synchronize access to the data windows being operated 
on and avoid duplication of effort.  Windows are assigned to the locks based
on the window's unique identifier. Generally, this value does not need to be modified.
Default is 128 * Number of Cores. 

* **`feature.iterable.batch_size`** -
Controls the size of the batch of data windows on which feature grams are computed and processed. 
The batch of data windows are all brought into memory during processing. 
As such a larger batch size will require more memory.
Default is 8 * Number of Cores.

* **`feature.iterable.streaming.enabled`** - 
Controls whether or not all features computed for a training request are hard referenced instead of soft referenced
via a cache where they might be evicted during training, requiring (automatic) re-computation.   
A value of true generally requires more heap memory during training than would be required if caching is used 
but should generally provide better performance without relying on very large cache 
(i.e. heap).
Default is false.

* **`labeled.feature.gram.caching.enabled`** - used to control whether or not memory and disk caching
can be used during feature gram extraction (e.g., model training).  Some models/classifiers provide 
constructors (CNN, DCASE) that enable the control over caching.  However, with recent changes to
hard referencing of features during training, this is largely unneeded, but could still be used in
very limited memory runtimes.  In this case, set this property to true AND request caching in your
classifier.
Default is false.


* **`labeled.feature.iterable.useSpark`** - deprecated until Spark support is deemed useful.

### Modeling 

#### GMM

* **`classifiers.gmm.unknown_threshold_coefficient`** - defines the `DEFAULT_UNKNOWN_THRESH_COEFF` used by the `GMMClassifier `when a value is not provided through a constructor.  This defines the threshold used during classification as a lower bound of the average log density below which data is classified as unknown by the model.   Default is 0.

####  DCASE and CNN

* **`classifiers.cnn.batch_size`** - Defines the default batch size for learning when it is not specified via a constructor.
Default is 32.
	 
* **`classifiers.cnn.verbose`** - if set to true, then additional logging on training progress of the DCASE and CNN models will 
be provided on standard out.  Default is false.

####  Ensemble
* **`classifiers.ensemble.kfold.verbose`** - provides verbose logging during k-fold evaluation in the ensemble classifier during training.
Default is false.

* **`classifiers.ensemble.kfold.k`** - defines the number of folds used by the ensemble classifier in evaluating models during training.
Default is 3.

* **`classifiers.ensemble.kfold.firstN`** - defines the _firstN_ value used in ensemble's k-fold evaluation of the models during training.
Default is 1000.

* **`classifiers.ensemble.kfold.maxClips`** - defines the maximum number of clips considered by ensemble's k-fold evaluation during training
after applying firstN and Mth properties. 
Default is 10000.

* **`classifiers.ensemble.kfold.mth`** - defines the _Mth_ value used in ensemble's k-fold evaluation of the models during training.
M defines the stride of items selecteded for inclusion in the evasluation  the firstN.
Default is 4.

#### Nearest Neighbor (KNN) 

* **`classifiers.nn.max_list_size`** - defines the default maximum number of features kept in the model, when not specified in a constructor.
Default is 1000.

* **`classifiers.nn.stddev_factor`** - defines the default multiplier on the standard deviation of feature distances to use when not
specified in a constructor.  This multiple controls the identification of outliers. 
Default is 3.

* **`classifiers.nn.reduction_ratio`** - defines the default compression ratio when not specified in a constructor.
This is used when the number of features exceeds the maximum list size for the model to merge features.
Default is 0.5.

####  Python-based 
* **`classifiers.python.executable`** - defines the location and name of the python executable.
Default is python.

* **`classifiers.python.use.source`** - used for development to point the PythonClassifier at the source tree instead of AISP_HOME when 
search for the python code base.
Default is false.

### Mongo Storage


* **`mongo.host `** -  the host name/ip address of the server running the Mongod server used to store sounds, models, cache, etc.
Default is localhost.

* **`mongo.port`** - the port on which Mongod server is running.
Default is 27017.

* **`mongo.username`** - The user name to use to access the Mongo server.
If not set, then not authentication is required to access the Mongod server.
Default is null.

* **`mongo.password`** -  Must be set if `mongo.username` is set and defines the password
to authenticate with the Mongod server.
Default is null.

* **`mongo.dbname`** -  the name of the database used to store sounds, models, cache, etc.  Generally, there is no reason to change this 
unless for example you want to run two REST servers, each using a separate database. Default is `soundDB`.

* **`mongo.compress.serialized-objects`** - controls whether or not serialized Java objects including models and sounds
are compressed before being stored in mongo.  
In one study, not compressing gets a 2x speed up in cpu performance, but sacrifices 3x in storage size (on W520 laptop with solid state drive)
Default is true.


### Miscellaneous

* **`com.ibm.watson.iot.sound.util.ClassFinder.classpath`** - adds 1 or more class paths to 
the paths searched by the utility `ClassFinder `class.  
This class is used by the `JavaScriptFactories `class to find classes relevant to the 
JavaScript files defining models.  In general, it does not need to be set, but
does in cases where the `ClassLoader `automatically appends class paths internally,
as is the case with the class loader used by Tomcat.
Default is null.

* **`logging.enabled`**- controls whether or not the `AISPLogger `outputs messages to standard 
output/error.

* **`multikeycache.enabled`** - controls whether or not the `AbstractMultiCache `and sub-classes
actually do any caching or not.  This might be disabled for inferencing-only systems that do not use
more than a single model, but this is largely used only for testing the impact of caching, 
and in general, should be enabled.
Default is true.

* **`httputil.timeout.seconds`** - the network timeout in seconds when using the HttpUtil class to make
http requests.  Default is 30.

* **`monitored.logging.knowns`** - used by the Gateway 
to define a comma-separated list of label values which are used to limit logging of known classifications.
Only sounds with any of the contained label values are logged. 
This is a bit of a hack and these values should really be defined with the Gateway UI, but 
for expediency with one of the POCs this is the quickest way to add the ability to limit
logging to a set of known label values.  Default is null so that all knowns are logged.

