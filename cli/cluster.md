
### cluster
<pre>
Finds clusters in labeled or unlabeled data.
Required options:
  -sounds csv list of (dir|metadata.csv) : specifies 1 or more a metadata.csv
     files referencing sounds or directories containing a metadata.csv.
Additional options:
  -clusters <n> : sets the number of clusters to use.
  -iterations <n> : sets the number of iterations to use.
  -clipLen double : splits sound recordings up into clips of the given
      number of milliseconds.  Only valid with local files.  It defaults to
      5000 when the -sounds option is provided.
      Set to 0 to turn off splitting of local sounds.
  -pad (no|zero|duplicate): when clips are shorter than the requests clip
      padding can be added to make all clips the same length. Some models may
      require this.  Zero padding sets the added samples to zero.  Duplicate
      reuses the sound as many times a necessary to set the added samples.
      Default is no padding.
  -verbose : cause extra messaging to be dipslayed on the console.
Examples:
  ... -sounds .
  ... -sounds . -clusters 4 -iteration 128 -clipLen 1000 -pad duplicate
</pre>
<a name="sound-info"></a>
### sound-info
<pre>
Get information about a set of sounds labeled with one or more 
metadata.csv files or directories containing one. Arguments that
that are comma-separated will be treated as a single data set.
Examples: 
  ...  metadata.csv
  ...  dir1,dir2/metadata.csv
  ...  metadata1.csv metadat2.csv mydir1,mydir2
</pre>
<a name="model-info"></a>
### model-info
<pre>
Get information about one or more models stored in the file system.
Options: 
   - verbose : give full detail on model, otherwise just the class name.
Examples: 
  ...  model.cfr
  ...  model1.cfr model2.cfr
</pre>