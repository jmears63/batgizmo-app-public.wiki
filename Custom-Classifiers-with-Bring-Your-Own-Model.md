Bring Your Own Model (BYOM) is a feature that allows custom classifiers based on Google's LiteRT to be imported into the BatGizmo app and used for classifying calls in live and viewed spectrograms. 

As an example, see the [BYOM file created by the AnuraPAM project at Hochschule für Technik und Wirtschaft Dresden](https://zenodo.org/records/24119698), which contains a classifier for frogs and toads. The full paper is [here](https://www.researchgate.net/publication/417176165_From_calls_to_conservation_AnuraPAM_a_ready-to-use_acoustic_classifier_for_Central_European_anurans).

## Requirements

You can use your model with BYOM if it satisfies these criteria:

* The input tensor expects raw audio data in FLOAT32 format.
* The output tensor is a series of logits corresponding to classes (usually, species). Again, in FLOAT32 format.
* The model expects data for a series of short time segments to be submitted at its input, possibly overlapping.

The app applies a sigmoid function to convert output logits to values in the range 0..1, used as the basis for the percentage displayed. This is so that species matching can be non exclusive, important if for example a segment contains calls from multiple species. This is the method that BirdNET uses.

The microphone sampling rate does not necessarily need to match the sampling rate expected by the model - the app will resample the raw data as required. It is ideal however if the model sampling rate does match the most common microphone rate, to minimize processing by the app.

## How to build a classifier pack

Here are the steps to build your own BYOM classifier pack:

* Train a model and build a .tflite file from it.
* Create a byom.json descriptor file as described below.
* Create a labels.json file, providing user facing names for each output class, in one or more languages.
* Zip them into a classifier pack structured as below. I recommend a naming convention like MyClassifier.byom.zip.

## Zip File Structure
```
MyClassifier
├── MyClassifier.tflite
├── byom.json
└── labels.json
```

The presence of the top level directory is optional but recommended. Its name, and the name of the tflite file are arbitrary, but I recommend following the convention shown where MyClassifier is the name of your classifier.

You can include other files in the zip if you wish; they will simply be ignored when the pack is imported.

## BYOM Descriptor

byom.json describes the model and its requirements so that the app knows how to use it. Here is an example:

```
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
```

* id is a unique name for the classifer, which should be short and human readable.
* The version is used to prompt the user to overwrite or cancel if they try to load the classifier when it is already loaded.
* displayName is a longer human readable name that will be shown in the Settings drop down menu.
* model/file names the tflite file in the zip archive.
* model/labels names the labels json file in the zip archive.
* model/sampleRateHz specifies the sampling rate that the model expects. The app will attempt to resample raw data as required to achieve this.
* model/inputSize is the number of raw audio samples in each segment processed by the model.
* model/outputSize is the number of output classes the model predicts.
* overlapFraction determines how much overlap the app should allow between consecutive raw data segments.
* minMicrophoneSampleRateHz is the minimum microphone sampling rate that makes sense for this model.
* detectionThreshold is used by the app to determine from the output logits which classes are present
* enableSuppressionsButton, if set true, allows the user to suppress specific classes. Don't enable this if there is a large number of output classes as the UI will be awkward to use.

## Class labels

The labels JSON file provides user facing names for each output class, and some per class settings. Here is an example:

```
"description": [
    "Latin",
    "English"
  ],
  "labels": [
    {
      "text": [
        "Abroscopus albogularis",
        "Rufous-faced Warbler"
      ],
      "discard": true,
      "disable_by_default": false
    },
    ...
}
```

* The initial array is a list of the language translations provided in this file. There must of course be at least one.
* The labels array provides an ordered list of labels corresponding to each output class, in order.
** "text" is a list of the translations.
* "discard", if true, specifies that the app should ignore this class.
* "disable_by_default", if true, specifies that the class should by default be checked in the suppressions list.


