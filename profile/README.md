# Welcome to the StepSync Ecosystem 🏃‍♂️📊

**StepSync** is a cross-platform activity tracking system designed to bridge the gap between mobile data collection and web-based data visualization.

### 🏗 Architecture
The system operates on a decoupled architecture allowing independent scaling of the mobile collector and the web dashboard.

* **📱 Mobile App (Data Producer):** React Native app that interfaces with device sensors (accelerometer/pedometer) to track movement in real-time.
* **☁️ Backend (The Bridge):** A central REST API that processes synchronization requests and manages user identity.
* **💻 Web Dashboard (Data Consumer):** An Angular application for deep-dive analytics, historical trends, and administrative management.

---

### 📂 Repository Index

| Component | Tech Stack | Repository | Status |
| :--- | :--- | :--- | :--- |
| **Mobile App** | React Native, TypeScript | [📱 stepsync-mobile](https://github.com/StepSync-Team/stepsync-mobile) | 🚧 In Development |
| **Web Dashboard** | Angular, TypeScript | [💻 stepsync-web](https://github.com/StepSync-Team/stepsync-web) | 🚧 In Development |
| **Backend API** | Node.js / Python | [⚙️ stepsync-backend](https://github.com/StepSync-Team/stepsync-backend) | 🚧 In Development |

---

### 🚀 Getting Started
To run the full system locally, please refer to the specific setup instructions in the **Backend** repository first, followed by the client applications.

### 👥 The Team
* **Bhavik Mundra** - Mobile Architecture & React Native Lead
* **Nisha Jangid** - Web Architecture & Angular Lead

---
*Built with ❤️ by the StepSync Team*