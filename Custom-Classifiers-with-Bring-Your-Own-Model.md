Bring Your Own Model (BYOM) is a feature that allows custom classifiers based on Google's LiteRT to be imported into the BatGizmo app and used for classifying calls in live and viewed spectrograms. You can use your model with BYOM if it satisfies these criteria:

* The input tensor expects raw audio data in FLOAT32 format.
* The output tensor is a series of logits corresponding to classes (usually, species). Again, in FLOAT32 format.
* The model expects data for a series of short time segments to be submitted at its input, possibly overlapping.

The app applies a sigmoid function to convert output logits to values in the range 0..1, used as the basis for the percentage displayed. This is so that species matching can be non exclusive, important if for example a segment contains calls from multiple species. This is the method that BirdNET uses.

The microphone sampling rate does not necessarily need to match the sampling rate expected by the model - the app will resample as required. It is ideal however if the model sampling rate does match the most common microphone rate, to minimize processing by the app.

BYOM classifier packs are fundamentally zip files which can be loaded using the "Import..." link at the bottom right of the Auto classification Settings:
<img width="486" height="459" alt="image" src="https://github.com/user-attachments/assets/ac044449-c7e5-47e1-bcf9-15340d2eeac1" />

Here are the steps to build your own BYOM classifier pack:

* Train a model and build a .tflite file from it.
* Create a byom.json descriptor file as described below.
* Create a labels.json file, providing user facing names for each output class, in one or more languages.
* Zip them into a classifier pack structured as below

## Zip File Structure

MyClassifier
├── MyClassifier.tflite
├── byom.json
└── labels.json

The presence of the top level directory is optional but recommended. Its name, and the name of the tflite file are arbitrary, but I recommend following the convention shown, where MyClassifier is the name of your classifier.

You can include other files in the zip if you wish; they will simply be ignored when the pack is imported.

## BYOM Descriptor

byom.json describes the model and its requirements so that the app knows how to use it. Here is an example:

{
    "id": "MyClassifier",
    "version": "1.0",
    "displayName": "MyClassifier (for bats)",
    "model": {
        "file": "MyClassifier.tflite",
        "labels": "labels.json",
        "sampleRateHz": 48000,
        "inputSize": 144000,
        "outputSize": 25
    },
    "overlapFraction": 0.25,
    "minMicrophoneSampleRateHz": 256000,
    "detectionThreshold": 0.25,
    "enableSuppressionsButton": true
}



