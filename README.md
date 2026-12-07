# pendigits-olhr-smartpen
underwater smartpen project

# pendigits-olhr-smartpen

Online Handwriting Recognition (OLHR) pipeline exploring kinematic pen-stroke trajectory classification—built as the analytical foundation for an AI-assisted underwater smart pen for coral restoration research.

## Project Phases
* **Part 1 — Problem Definition & Literature Review:** Defined the operational bottleneck of manual underwater reef survey transcription and established a hybrid 1D CNN-BiLSTM architecture grounded in IMU/force-sensor OLHR research.
* **Part 2 — Data Wrangling & EDA (Current):** Cleaned, engineered kinematic stroke features, and analyzed the UCI `pendigits` trajectory dataset (`10,992` samples).
* **Part 3 — Model Training & Interactive Mouse-Stroke Demo (Upcoming):** Train and compare sequence/tabular classifiers and deploy an interactive HTML5 canvas demo to transcribe live mouse-drawn strokes.

## Dataset & Feature Engineering (`Part 2`)
* **Source:** UCI Pen-Based Recognition of Handwritten Digits (`pendigits` via OpenML).
* **Preprocessing:** Verified zero missing/duplicate records, engineered step-to-step Euclidean velocity distances (`step_dist_1`–`7`) and `total_path_length`, removed zero-variance bounding-box constants identified during correlation analysis, and scaled features to `[0, 1]`.

---

## Author & Attribution

* **Primary Author & Reviewer:** Ty Whittlesey
* **Generative Assistance:** Documentation and data-wrangling code scaffolding were developed with assistance from Gemini (Google, 2026) and reviewed, executed, and validated by Ty Whittlesey.

### Reference
Google. (2026). *Gemini* (December 2026 version) [Large language model]. https://gemini.google.com/
