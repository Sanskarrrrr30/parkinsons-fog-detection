# Freezing of Gait Detection in Parkinson's Disease

Freezing of Gait (FoG) is a symptom of Parkinson's disease where a person suddenly cannot step forward, which can cause falls. This project uses wearable sensor signals and a Support Vector Machine (SVM) to classify each moment as normal movement or freezing.

## Paper

**Freezing of Gait Detection in Parkinson's Disease Using Multi-modal Features and Support Vector Machine**
Adrika Shukla, Krati Goyal, Sanskar Dewangan, Dr. A. Umamageswari
IJIRT, Volume 12, Issue 11, April 2026. [Read the paper](https://ijirt.org/publishedpaper/IJIRT195446_PAPER.pdf)

This is a team project. [Sanskarrrrr30](https://github.com/Sanskarrrrr30) worked on the data and research. The notebook was first uploaded to [Aaddrriikkaa15's repository](https://github.com/Aaddrriikkaa15/FOG-Detection-in-Parkinson-s-disease-using-SVM), and the original commits are kept here.

## How it works

1. **Load:** combine the patients' recordings into one table of 5,327,047 samples (EEG, EMG, accelerometer and skin conductance signals).
2. **Balance:** take 250,000 random samples from each class, so both are equally represented.
3. **Split:** use 80% for training and 20% for testing.
4. **Train:** scale the features and fit a linear SVM, choosing `C` with a 3-fold grid search (best value: 1).
5. **Evaluate:** accuracy, precision, recall, F1-score and a confusion matrix.

## Results

From the main run in the notebook, on 100,000 test samples (the paper reports about 70% accuracy from a separate run):

| Metric | Score |
|---|---|
| Accuracy | 0.69 |
| Precision (FoG) | 0.72 |
| Recall (FoG) | 0.61 |
| F1-score (FoG) | 0.66 |

![Confusion matrix of the SVM on the test samples](docs/confusion-matrix.png)

## Run it

The notebook was written for Google Colab.

1. Open the [dataset folder](https://drive.google.com/drive/folders/1uFbSCni5KGfe4jp7N1U7ftOg47TI9rrT?usp=drive_link) and add it to your own Google Drive as `MyDrive/Filtered Data`. It should contain one folder per patient with `.txt` files inside.
2. Open `FoG Detection with SVM.ipynb` in [Google Colab](https://colab.research.google.com/) and run the cells from the top.

To run it on your own computer instead, install the packages with `pip install -r requirements.txt`, skip the two Google Drive cells, and set `data_path` to your local copy of the data.

## Known limits

- **Sensor comparison:** the 1.00 scores in the sensor-combination section are not valid. The accelerometer column list includes the label column, so the model sees the answer. The paper reports the same perfect scores for the accelerometer and its combinations, so those should not be relied on either. This section needs a rerun with the label removed. The later metrics table and second confusion matrix came from other runs and do not match the results above.
- **Random split:** neighbouring samples from one patient can land in both training and test data. Testing on patients the model has never seen would be a stricter check.
- **Windows:** sliding windows are plotted in the notebook, but the model is trained on individual samples.
- This is a student research project, not a medical tool.

## Data source

The paper uses the Multimodal Dataset for Freezing of Gait Detection, recorded from 12 patients:

- Zhang, W. et al. "Multimodal Data for the Detection of Freezing of Gait in Parkinson's Disease." *Scientific Data* 9, 606 (2022). https://doi.org/10.1038/s41597-022-01713-8
- Li, H. "Multimodal dataset of freezing of gait in Parkinson's disease." Mendeley Data (2021). https://doi.org/10.17632/r8gmbtv7w2.3

## Built with

Python, Pandas, NumPy, Scikit-learn, Matplotlib and Seaborn
