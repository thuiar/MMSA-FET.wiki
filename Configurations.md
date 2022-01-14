Config files in MMSA-FET are json files containing 3 sections: `audio`, `video` and `text`. An overall template is shown [here](https://github.com/FlameSky-S/MMSA-FET/wiki#3-config-file). In this page, detailed configurations for each tool is introduced. 

## 1. Audio Tools

### 1.1 Librosa

```javascript
{
  "audio": {
    "tool": "librosa",
    "sample_rate": null, // null means auto detect
    "args": {
      "mfcc": {
        "n_mfcc": 20,
        "htk": true
      },
      "rms": {}, // remove this line if you don't need rms feature
      "zero_crossing_rate": {}, // remove this line if you don't need zero_crossing_rate feature
      "spectral_rolloff": {}, // remove this line if you don't need spectral_rolloff feature
      "spectral_centroid": {} // remove this line if you don't need spectral_centroid feature
      // add more supported features listed on this page:
      // https://librosa.org/doc/latest/feature.html
    }
  }
}

```

### 1.2 openSMILE

### 1.3 Wav2vec2

## 2. Video Tools

### 2.1 OpenFace

### 2.2 Mediapipe

## 3. Text Tools

### 3.1 BERT

### 3.2 XLNet