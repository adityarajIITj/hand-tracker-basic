# ✋ Real-Time Hand Tracking Interactive System

An interactive, real-time hand tracking system built using computer vision and MediaPipe.  
This project detects hand movements through a webcam and allows users to interact with a dynamic particle graph using gestures.

---

## 🚀 Features

- 🔍 Real-time hand detection using MediaPipe
- ✋ Finger landmark tracking (21 key points)
- 🤏 Pinch gesture detection to attract particles
- 🖐️ Open hand gesture to release particles
- 🌐 Interactive particle graph simulation
- ⚡ Smooth real-time rendering using HTML5 Canvas

---

## 🧠 How It Works

- The system uses **MediaPipe Hands** to detect hand landmarks from webcam input  
- Pinch gesture is calculated based on distance between thumb and index finger  
- Open palm detection is based on hand spread  
- A physics-based particle system reacts to gestures:
  - 🤏 Pinch → attracts nodes  
  - 🖐️ Open hand → repels nodes  

---

## 🛠️ Technologies Used

- HTML5, CSS3, JavaScript  
- MediaPipe Hands  
- Canvas API  
- Camera Utils (MediaPipe)  

---

## 📁 Project Structure

```
hand-tracking/
│── index.html        # Main application file
│── package.json      # Local server script
```

---

## ▶️ How to Run

> ⚠️ IMPORTANT: Camera requires secure context (localhost)

### Step 1: Clone the repository
```bash
git clone https://github.com/your-username/hand-tracking.git
cd hand-tracking
```

### Step 2: Start local server
```bash
npm start
```

### Step 3: Open in browser
http://127.0.0.1:8080

---

## 🎮 Controls

- 🤏 Pinch (thumb + index close) → Attract particles  
- 🖐️ Open hand → Repel particles  
- ✋ Move hand → Control interaction area  

---

## 💡 Applications

- Gesture-based user interfaces  
- Touchless control systems  
- Interactive visualizations  
- Gaming and AR/VR interaction  
- Accessibility tools  

---

## 📸 Demo

> Add screenshots or GIF here (recommended for better impact)

---

## 📌 Future Improvements

- Multi-hand tracking  
- Gesture classification (custom gestures)  
- Integration with external applications  
- Performance optimization  

---

## 👨‍💻 Author

Aditya  
First-year AI & Data Science Student  

---

## ⭐ If you like this project

Give it a star ⭐ on GitHub!
