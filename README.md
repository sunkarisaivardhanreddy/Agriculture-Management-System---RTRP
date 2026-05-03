🎓 Face Recognition Based Attendance System

An **AI-powered attendance management system** that uses **facial recognition** to automatically mark attendance in real-time. This system eliminates manual effort and improves accuracy, security, and efficiency in attendance tracking. 

---

## 📌 Project Overview

This project is designed to automate attendance using **computer vision and machine learning** techniques. It detects and recognizes faces through a webcam and records attendance in both **CSV files and a MySQL database**. 

---

## 🚀 Features

* 👤 Student Registration with Face Data
* 🔐 Secure Login System (Admin)
* 📸 Real-Time Face Detection & Recognition
* 🗂️ Automatic Attendance Marking
* 🧠 Model Training Module
* 📊 Attendance Reports (CSV / Database)
* 🖥️ User-Friendly GUI using Tkinter

---

## 🏗️ System Architecture

The system is divided into three main layers: 

* **Presentation Layer** → Tkinter GUI
* **Business Logic Layer** → Face recognition, training, attendance
* **Data Layer** → MySQL + CSV storage

---

## 📁 Project Structure

```
Face-Recognition-Attendance/
│── attendance.py
│── attendance.csv
│── databaseTest.py
│── developer.py
│── face_recognition.py
│── helpsupport.py
│── login.py
│── register.py
│── student.py
│── train.py
│── main.py
│── README.md
```

---

## ⚙️ Technologies Used

* **Programming Language:** Python 3.8+ 
* **Libraries:**

  * OpenCV
  * NumPy
  * Pandas
  * face_recognition
  * Tkinter
* **Database:** MySQL / CSV 

---

## 💻 System Requirements

### Software

* Python 3.8+
* VS Code / PyCharm
* MySQL Server

### Hardware

* Minimum 4GB RAM
* Webcam (720p or higher)
* Intel i3 or above processor 

---

## 🔧 Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Setup MySQL Database:

* Create database: `face_recognition`
* Configure credentials in your code

---

## ▶️ How to Run

```bash
python main.py
```

---

## 🔄 Workflow

1. Register student details + capture face
2. Train the model using `train.py`
3. Run the system
4. Face is detected and recognized
5. Attendance is automatically recorded with date & time 

---

## 📊 Output

* Attendance stored in:

  * `attendance.csv`
  * MySQL Database

Includes:

* Name
* Date
* Time

---

## 🧪 Testing

The system has been tested for:

* Face recognition accuracy
* Duplicate attendance prevention
* Admin login validation
* Real-time performance (<2 seconds recognition) 

---

## ✅ Advantages

* Contactless attendance
* Reduces proxy attendance
* Saves time
* High accuracy
* Easy to use GUI 

---

## 🔮 Future Scope

* Mobile App Integration
* Cloud Database
* Face Spoof Detection
* Multi-camera support
* LMS Integration 

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork the repository and submit pull requests.

---

## 📧 Contact

For queries or support, feel free to reach out.
