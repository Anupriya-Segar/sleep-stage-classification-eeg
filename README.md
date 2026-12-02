# Sleep Stage Classification Using EEG Signals

A machine learning project to classify sleep stages from EEG signals, comparing traditional machine learning and deep learning approaches.

## 📌 Project Overview

This project explores the classification of five sleep stages using EEG recordings from the [Sleep-EDF Expanded dataset (PhysioNet)](https://physionet.org/content/sleep-edfx/1.0.0/).

Three models are implemented and compared: Random Forest, 1D CNN and CNN-LSTM. The project covers EEG preprocessing, feature extraction, model development and subject-level evaluation.

## 📊 Dataset

**Source:** [Sleep-EDF Expanded – PhysioNet](https://physionet.org/content/sleep-edfx/1.0.0/)

- Recordings: 153 sleep-cassette recordings processed
- EEG channels: Fpz-Cz and Pz-Oz
- Sampling frequency: 100 Hz
- Epoch duration: 30 seconds (3,000 samples per channel)
- Sleep stages: Wake, N1, N2, N3 and REM
- N3 combines the original N3 and N4 stages.

## ⚙️ Methodology

The project follows a structured workflow:

1. **Data Loading:** Load EEG recordings and sleep-stage annotations from EDF files using MNE.
2. **Preprocessing:** Select EEG channels, apply 0.5–30 Hz bandpass filtering, trim wake periods and perform per-epoch normalisation.
3. **Feature Extraction:** Extract time-domain and frequency-domain features for Random Forest.
4. **Model Development:** Train and compare three classification models.
5. **Evaluation:** Use Leave-One-Subject-Out (LOSO) validation to assess performance on held-out subjects.

## 🤖 Models Implemented

| Model | Input | Approach |
|---|---|---|
| Random Forest | Handcrafted features | Traditional ML |
| 1D CNN | Raw EEG signals | Convolutional neural network |
| CNN-LSTM | Raw EEG signals | Convolutional and recurrent architecture |

Class weighting is used to address class imbalance.

**Evaluation metrics:** Accuracy, Balanced Accuracy, Precision, Recall, Macro F1-score and Cohen's Kappa.

## 🔍 Key Findings

- Random Forest achieved the highest overall accuracy.
- 1D CNN achieved stronger balanced accuracy and macro F1-score.
- CNN-LSTM did not improve classification performance in this experiment.
- N1 was the most challenging sleep stage to classify.

## ⚠️ Limitations

- Only two EEG channels were used; EOG and EMG signals were excluded.
- Evaluation was restricted to 30 selected subjects, although preprocessing covered 153 recordings.
- Hyperparameter tuning was limited.
- CNN-LSTM processes individual 30-second epochs rather than consecutive epochs.

## 🚀 Future Improvements

- Extend evaluation to all 153 processed recordings.
- Explore additional EEG, EOG and EMG channels.
- Incorporate consecutive epochs to capture temporal dependencies.
- Perform systematic hyperparameter tuning.

## 🛠️ Technologies

Python · MNE · NumPy · Pandas · SciPy · Scikit-learn · TensorFlow/Keras · Matplotlib · Seaborn

## 📁 Project Files

- `Sleep_Stage_Classification_EEG.ipynb` – Data exploration, preprocessing, feature extraction, model development and evaluation.

---

**📄 Project Presentation:** [View the presentation](Sleep_Stage_Classification_EEG_final.pptx)

**📂 Dataset:** [Sleep-EDF Expanded – PhysioNet](https://physionet.org/content/sleep-edfx/1.0.0/)
