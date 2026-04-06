A deep learning project that detects drowsiness from EEG signals using the DROZY dataset.
EEG data is processed, features are extracted, and two neural network architectures (LSTM and Dense) are trained and compared for binary drowsiness classification.

**Dataset**
Source: DROZY Dataset (PSG EEG recordings in .edf format)
Subjects: 14 subjects, up to 3 PVT sessions each (36 EDF files total)
Channels Used: C3, C4 (central EEG electrodes)
Sampling Rate: 512 Hz

**Project workflow**
Data Loading — EDF files read using MNE, resampled to 512 Hz, C3/C4 channels selected
Windowing — Signal split into 10-second non-overlapping windows
Feature Extraction — Per window, 6 features computed per channel
Labeling — Drowsy = 1 if Higuchi Fractal Dimension (HFD) < 1.60, else 0
Preprocessing — Label encoding, StandardScaler normalization
Model Training — Two architectures trained and evaluated



Model  | Architecture | Val Accuracy 
| LSTM | 7-layer stacked LSTM + Dropout | ~99.65% |
| Dense (MLP) | 6-layer Dense + Dropout | ~99.65% |

Both models trained for 100 epochs with batch size 16, binary crossentropy loss, Adam optimizer.

**Dataset Split**
Train: 3,398 samples (80%)
Test: 850 samples (20%)
Stratified split with random_state=42

**Tech Stack**
Python, MNE, Antropy, TensorFlow/Keras, Scikit-learn, Pandas, NumPy, Matplotlib, SciPy

**Requirements**
mne
antropy
tensorflow
scikit-learn
pandas
numpy
matplotlib
scipy

**Files**
drowsiness_detection.ipynb` — Main notebook (EEG processing + model training)

