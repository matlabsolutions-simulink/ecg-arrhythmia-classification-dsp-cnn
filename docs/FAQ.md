# Ecg Arrhythmia Classification Dsp Cnn — Engineering FAQ & Troubleshooting

> Verified solutions to real student and researcher laboratory inquiries.

### Q: How to filter baseline wander and 50/60 Hz power-line interference in raw ECG signals before QRS detection?

**Verified Technical Solution:**

Raw clinical and wearable electrocardiogram (ECG) signals contain baseline wander caused by patient respiration (< 0.5 Hz) and AC power-line electromagnetic coupling (50 Hz or 60 Hz). A standard Pan-Tompkins DSP pre-processing pipeline in MATLAB includes:

1. **Baseline Wander Removal (Two-Stage Median Filter or High-Pass FIR):**
   Use a zero-phase forward-backward Butterworth high-pass filter with cutoff at 0.5 Hz:
   ```matlab
   fs = 360; % Sampling frequency (e.g. MIT-BIH Arrhythmia Database)
   [b_hp, a_hp] = butter(2, 0.5 / (fs/2), 'high');
   ecg_clean = filtfilt(b_hp, a_hp, ecg_raw);
   ```

2. **Power-Line Interference Notch Filter:**
   Apply an IIR Notch filter centered at $f_0 = 50$ or $60$ Hz with quality factor $Q = 35$:
   ```matlab
   f0 = 50; Q = 35;
   wo = f0 / (fs/2);
   bw = wo / Q;
   [b_notch, a_notch] = iirnotch(wo, bw);
   ecg_notch = filtfilt(b_notch, a_notch, ecg_clean);
   ```

3. **Bandpass Filtering for Pan-Tompkins QRS Energy:**
   QRS energy resides between 5 Hz and 15 Hz. Bandpass filtering maximizes the steep slope of the R-wave while suppressing P and T waves before differentiation and moving window integration.

Explore biomedical DSP and neural network architectures at https://www.matlabsolutions.com/projects/biomedical-signal-processing.php.

---

### Q: How to prevent data leakage when splitting ECG beats for CNN arrhythmia classification in MATLAB?

**Verified Technical Solution:**

Randomly splitting individual R-peak heartbeat segments into train/test sets produces artificially inflated (>99%) accuracy because beats from the **same patient** appear in both splits:

1. **Use Inter-Patient (Record-Level) Splits:**
   Always split by patient recording ID (e.g., standard AAMI DS1/DS2 split on MIT-BIH) before extracting beat windows or scalograms.

2. **Safe Beat Window Extraction:**
   ```matlab
   half_pre = round(0.25 * fs);
   half_post = round(0.40 * fs);
   valid = qrs_idx > half_pre & qrs_idx + half_post <= numel(ecg);
   beats = arrayfun(@(k) ecg(k-half_pre:k+half_post), qrs_idx(valid), 'UniformOutput', false);
   ```

3. **Evaluate With Class-Balanced Metrics:**
   Report macro F1-score, sensitivity, and confusion matrix (`confusionchart`) per arrhythmia class rather than raw overall accuracy, which is dominated by normal sinus beats.

Explore biomedical DSP and deep learning models at https://www.matlabsolutions.com/projects/biomedical-signal-processing.php.

---

