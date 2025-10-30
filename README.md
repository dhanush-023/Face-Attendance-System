# ⚡ Face Recognition Attendance System

A smart **AI-powered Attendance Management System** built with **Python**, **OpenCV**, and **Face Recognition**.  
It leverages **real-time facial recognition** to automate attendance marking and provides a clean **Tkinter GUI** for managing users efficiently.

---

## ✨ Key Features

- 🎥 **Live Face Detection & Recognition** using your webcam  
- 📊 **Automatic Excel Attendance Logs** (daily basis)  
- 🧍‍♂️ **Employee Face Registration** with name entry  
- 🚫 **Duplicate Detection** – prevents multiple entries per day  
- 🧾 **Excel-based Attendance Tracking** (auto-created daily)  
- 🗂️ **Auto Folder Management** for data organization  

---

## 🗃️ Project Structure

```
Face_Recognition_Attendance/
│
├── faces/                  # Saved face encodings (.pkl)
├── attendance/             # Daily attendance Excel sheets
│
├── main.py                 # Main application file (GUI + Recognition logic)
├── requirements.txt         # Project dependencies
└── README.md                # Documentation
```

---

## ⚙️ Installation & Setup

### 🧩 Prerequisites
Ensure you have the following installed:
- Python 3.8+
- Working webcam

### 📦 Install Dependencies
```bash
pip install opencv-python face-recognition pandas openpyxl
```

> ⚠️ **Note:**  
> If you face errors with `face-recognition`, install `dlib` first:
> ```bash
> pip install dlib
> ```

---

## 🧠 How It Works

### 🧍 1. Register New Employee
1. Click **“➕ Create New Employee”** in the GUI.  
2. Enter employee name.  
3. Webcam opens — press **‘c’** to capture face.  
4. System saves the encoding and auto-marks attendance for that day.  

### 📸 2. Mark Attendance
1. Click **“📷 Scan for Attendance”**.  
2. The app loads all stored encodings.  
3. On detecting a known face, it:
   - Logs **name + timestamp** in Excel (`attendance/YYYY-MM-DD.xlsx`)  
   - Displays a popup confirmation  
   - Skips if already signed in  

---

## 📅 Attendance File Format

| Name | Time |
|------|------|
| Dhanush | 09:12:18 |
| Priya | 09:14:56 |
| Rahul | 10:01:33 |

Files are automatically created per day, for example:  
`attendance/2025-10-30.xlsx`

---

## 🖥️ GUI Overview

| Button | Function |
|---------|-----------|
| ➕ Create New Employee | Add and register a new employee face |
| 📷 Scan for Attendance | Start live recognition and mark attendance |

---

## 🧾 Code Overview (Summary)

| Section | Function | Description |
|----------|-----------|-------------|
| `mark_attendance(name)` | Writes or updates Excel sheet | Marks current time for recognized faces |
| `create_employee_popup()` | Tkinter popup | Registers new employee and captures face |
| `capture_face()` | Face encoding & saving | Stores .pkl file and auto marks attendance |
| `scan_attendance_popup()` | Recognition loop | Matches faces and logs attendance |
| Tkinter Main Window | GUI root | Handles main app buttons and visuals |

---

## 🧬 How Face Recognition Works

1. Captured face → converted into a **128-dimension vector** using `face_recognition.face_encodings()`  
2. These vectors are stored as `.pkl` files in the `faces/` folder.  
3. During scanning, each live frame’s encoding is compared with saved encodings via:
   ```python
   face_recognition.compare_faces(known_encodings, current_encoding)
   ```
4. A match triggers automatic attendance marking.  

---

## 🚀 Future Enhancements

- ☁️ **Cloud Sync** (Firebase / Database)  
- 🧠 **AI-based Accuracy Improvements**  
- 🔐 **Admin Dashboard & Login**  
- 📱 **Flutter Mobile App Integration**  
- 📈 **Attendance Analytics and Reports**  

---

## 👨‍💻 Author

**Dhanush P**  
💼 *AI/ML Engineer*  
📧 *Face Recognition Attendance System Developer*  

---

## 🏷️ License

This project is open-source and distributed under the [MIT License](LICENSE).

---

## 💡 Tips

- Ensure proper lighting and camera alignment for best recognition results.  
- Each `.pkl` file inside `faces/` represents one registered user.  
- Delete or rename `.pkl` files to manage users manually.  
- Use consistent face angle and lighting during registration.
