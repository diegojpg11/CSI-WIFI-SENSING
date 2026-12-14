# Project OMINOUS — CSI WiFi Sensing

Device-free indoor zone tracking using WiFi CSI, three ESP32-S3 boards, and machine learning.

OMINOUS detects which area of a room someone is standing in using changes in WiFi signals. No cameras or wearable devices required.

### How It Works
Three ESP32-S3 boards collect WiFi CSI data and send it to a Python server. A kNN model trained on approximately 15,000 labeled samples predicts the person's zone in real time. A live web dashboard displays the results.

### Challenges & Lessons Learned
- My initial signal-strength positioning approach didn't work reliably. Switching to pattern recognition solved much of the problem.
- After two weeks without use, accuracy dropped due to changes in the radio environment. Recollecting data and retraining restored performance.

### Limitations & Future Work
Currently tracks zones rather than exact coordinates. It also has a dead zone near one receiver and requires occasional recalibration. Adding a fourth board is the next planned improvement.

### Tech Stack
ESP32-S3 · C · ESP-IDF · Python · NumPy · scikit-learn · joblib

### Running
```bash
python ominous_collect.py
python ominous_train.py
python ominous_live.py
```
Open `http://localhost:8080` to view the dashboard.

Network credentials and IP addresses are excluded from the repository.

**Author:** Diego · [LinkedIn](https://www.linkedin.com/in/diegocoding/)
