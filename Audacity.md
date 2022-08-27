## Labeling with Audacity
[Audacity](https://www.audacityteam.org) is an open source UI tool used to work with audio files.  Among many of its capabilities
are playback, visualization and labeling of audio segments.  Our focus here is on using Audacity to define labels and convert them
into the metadata.csv file format required by the CLI tools.

After opening an audio file (and viewing the spectrogram),  we can apply label values as shown below:

<img src="images/Audacity-Labels.jpg"> 

In short:

1. Open audacity on a selected wav file (myaudio.wav).
1. Click in the spectrogram and drag to select/identify a segment of the sound.  
1. Then use the Edit->Label->Add option or it short-cut to create and label the selected segment. 
1. Use the Export->Labels option to save the labels as a text file to disk (e.g. myaudio.txt).
1. Use the [audacity2metadata](audacity2metadata) CLI to convert the Audacity labels file to a metadata.csv file:
    * `audacity2metadata -label state -wav myaudio.wav -audacity myaudio.txt > metadata.csv`
    * Note: this requires python 3.  If you're default python command is not python 3, set the PYTHON env var to be the name of your python 3 executable (e.g. export PYTHON=python3.8).
1. Use the sound-info CLI to test the metadata file:
    * `sound-info -sounds metadata.csv`
