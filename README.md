# Cat vs Dog Sound Classifier 🎵🐱🐶

A machine learning model that classifies whether an audio clip belongs to a cat or a dog using MFCC features and Logistic Regression.

## Features
- Audio preprocessing with librosa
- MFCC feature extraction (13 coefficients)
- Logistic Regression model for classification
- Achieved 88% accuracy on test set

## Usage
1. Place audio files in `data/`
2. Run the notebook in `notebooks/audio_classification.ipynb`
3. Train model and test predictions

## Future Improvements
- Use CNNs with spectrograms for better accuracy
- Support more animal sounds
