# 🧠 Face Recognition Attendance System

A Python-based **Face Recognition Attendance System** that uses a webcam to detect, recognize, and mark attendance automatically.  
It features a **Tkinter GUI** for easy interaction and stores attendance records in Excel files.  

---

## 🚀 Features

✅ **Real-Time Face Recognition** using the webcam  
✅ **Automatic Attendance Logging** in Excel format  
✅ **Tkinter GUI** for managing employees and attendance  
✅ **Face Registration System** (add new employee faces easily)  
✅ **Duplicate Prevention** – warns if attendance already marked  
✅ **Auto-folder creation** for faces and attendance logs  

---

## 📂 Project Structure

```
Face_Recognition_Attendance/
│
├── faces/                   # Stores face encodings as .pkl files
├── attendance/              # Stores daily attendance Excel files
│
├── main.py                  # Main application script (Tkinter + OpenCV + Face Recognition)
├── README.md                # Project documentation
│
└── requirements.txt         # Python dependencies
```

---

## 🧩 Dependencies

Make sure you have the following installed:

| Library | Description |
|----------|-------------|
| `opencv-python` | For webcam access and image capture |
| `face-recognition` | For facial encoding and matching |
| `pandas` | For managing Excel-based attendance |
| `tkinter` | For GUI components |
| `pickle` | For saving face encodings |
| `openpyxl` | For writing to Excel files |

### 🛠 Install Dependencies

Run the following command:

```bash
pip install opencv-python face-recognition pandas openpyxl
```

> **Note:**  
> You may need to install `dlib` separately if `face-recognition` fails:
> ```bash
> pip install dlib
> ```

---

## 🏗️ How It Works

### 1️⃣ **Add New Employee**
- Click **“➕ Create New Employee”** in the GUI.
- Enter the employee’s name.
- Webcam opens → press **‘c’** to capture the face.
- The face encoding is saved as a `.pkl` file in the `faces/` directory.
- The system **automatically marks attendance** for the newly added employee.

### 2️⃣ **Mark Attendance**
- Click **“📷 Scan for Attendance”**.
- The system loads all registered face encodings.
- As the webcam detects a known face, it:
  - Marks the name and time in an Excel file (inside `attendance/`).
  - Shows a **popup message** confirming attendance.
  - If attendance is already marked, it displays **“Already signed in today”**.

### 3️⃣ **Attendance File**
- Each day gets a new Excel file named like:
  ```
  attendance/2025-10-30.xlsx
  ```
- Columns include:
  | Name | Time |
  |------|------|
  | John | 09:13:24 |
  | Emma | 09:47:55 |

---

## 🖥️ GUI Overview

| Button | Description |
|---------|-------------|
| ➕ Create New Employee | Register a new employee face |
| 📷 Scan for Attendance | Start live recognition and mark attendance |

---

## 📸 Keyboard Controls

| Key | Action |
|-----|--------|
| `c` | Capture a new face |
| `q` | Quit the camera window |

---

## ⚙️ Code Overview (Summary)

| Section | Function | Description |
|----------|-----------|-------------|
| `mark_attendance(name)` | Writes or updates Excel sheet | Marks current time for a recognized person |
| `create_employee_popup()` | Tkinter popup | For registering new employees |
| `capture_face()` | Captures face encoding | Saves `.pkl` encoding and marks attendance |
| `scan_attendance_popup()` | Face recognition loop | Scans faces and marks attendance if matched |
| Tkinter main window | GUI | Displays main interface buttons |

---

## 🧠 How Face Recognition Works

1. When a new face is captured, `face_recognition.face_encodings()` extracts a **128-dimension face embedding**.  
2. These encodings are saved using Python’s `pickle` library.  
3. During scanning, the live frame’s face encodings are compared with known encodings using:
   ```python
   face_recognition.compare_faces(known_encodings, current_encoding)
   ```
4. If a match is found, attendance is marked.

---

## 📅 Example Output

**attendance/2025-10-30.xlsx**

| Name | Time |
|------|------|
| Dhanush | 09:12:18 |
| Priya | 09:14:56 |
| Rahul | 10:01:33 |

---

## 🧾 Future Enhancements

🔹 Add **Firebase / Database integration** for cloud-based storage  
🔹 Add **admin login & dashboard**  
🔹 Add **photo thumbnails** in Excel/CSV  
🔹 Integrate with **Face Mark System mobile app** (Flutter + Firebase)  
🔹 Enable **offline recognition** and **attendance analytics**

---

## 🧑‍💻 Author

**Dhanush P**  
📧 *AI/ML Developer & Full Stack Intern*  
🌐 Project: *Face Recognition Attendance System*  

---

## 🏷️ License

This project is open-source and available under the [MIT License](LICENSE).

---

## 💡 Notes

- Make sure your camera is properly connected before starting.  
- For best accuracy, ensure proper lighting and only one face in the frame when registering.  
- You can delete any `.pkl` file from the `faces/` directory to remove an employee.
