# 🛡️ Anti Face Spoofing Detection using Image Processing & Anomaly Detection

## 📌 Overview
Face spoofing attacks — using printed photos, videos, or 3D masks — are a growing threat to biometric authentication systems.  
This project tackles the problem by combining **deep learning (Xception CNN)**, **image processing**, and **anomaly detection** to accurately differentiate between real and fake faces.

The system is deployed as:
- A **Flask-based web application** for real-time detection.
- A **Tkinter GUI** for offline usage.
- An integrated pipeline for preprocessing, prediction, and visualization.

---

## 🚀 Features
- **High-accuracy detection** of spoofed faces.
- **Xception architecture** fine-tuned for spoof detection.
- **Data augmentation** for robust model generalization.
- **Flask Web App** for user-friendly, real-time predictions.
- **Tkinter GUI** with bar chart visualization.
- **Probability-based outputs** (e.g., "Real: 95.6%, Fake: 4.4%").
- **Model portability** with `.h5` format.

---

## 📂 Project Structure
```
project/
│── main.py              # Real-time detection script
│── proj.py              # Model training & evaluation
│── tkinter_app.py       # GUI application
│── pre.txt              # Preprocessing config/notes
│── model/               # Saved model (.h5)
│── dataset/             # Training & testing data (ignored in Git)
│── requirements.txt     # Python dependencies
│── README.md            # Project documentation
│── .gitignore           # Git ignore rules
```
---

## ⚙️ Tech Stack
- **Python 3.x**
- **TensorFlow / Keras**
- **OpenCV**
- **NumPy, Pandas**
- **Matplotlib**
- **Flask**
- **Tkinter**

---

## 🛠 Installation
1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/anti-face-spoofing.git
   cd anti-face-spoofing
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate   # Mac/Linux
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download or prepare dataset**
   - Store training/testing images inside `dataset/` (this folder is ignored by Git).

---

## ▶️ Usage

### **Run Web Application**
```bash
python main.py
```
- Upload an image via browser and view results instantly.

### **Run GUI Application**
```bash
python tkinter_app.py
```
- Upload image and see real/fake probabilities with a bar chart.

### **Train Model**
```bash
python proj.py
```

---

## 📊 Model Details
- **Base Model**: Xception (pre-trained on ImageNet)
- **Fine-tuning**: Added custom dense layers, dropout, and sigmoid output.
- **Image Size**: 600x600 px, normalized to [0,1].
- **Loss Function**: Binary Cross-Entropy
- **Optimizer**: Adam
- **Output**: Real vs Fake probability

---

## 📈 Results
- **Training Accuracy**: ~X%  
- **Validation Accuracy**: ~Y%  
- Robust to multiple spoofing techniques (photos, videos, masks).
- Edge cases (low resolution, heavily manipulated images) slightly reduce performance — can be improved with larger datasets.

---

## 📌 Applications
- **Banking & Financial Services**
- **Access Control Systems**
- **Mobile & Device Authentication**
- **Government & Security Agencies**

---

