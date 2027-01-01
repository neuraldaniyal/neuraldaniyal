# Syed Daniyal Shah

AI graduate from Rawalpindi, Pakistan. I like building things that actually run. A model is only half the job until someone can use it from their phone.

I finished my BS in Artificial Intelligence at PMAS-AAUR (Barani Institute of IT) in 2026. Most of what I know came from building projects, watching them break, and fixing them.

### What I've been building

**Fruit quality grading, my final year project**

A camera watches fruit moving on a conveyor belt, grades each one A, B or C, and names the variety: Sindhri, Chaunsa and Anwar Ratol mangoes, red and green apples, and bananas.

We started with YOLOv8 to find each fruit first and then classify it. It worked, but running two models on every fruit was too slow for a moving belt. So we dropped the detection step and trained a single multi-task EfficientNet-B0 that does both jobs in one pass. On our test set it got 93.3% right on grade and 97.2% on variety.

I also built the iOS app the farm owner uses: live scanning, batch reports and a weekly summary.

[iOS app](https://github.com/neuraldaniyal/fruit-disease-detection-ios) · [Backend and trained model](https://github.com/neuraldaniyal/Disease-Detection-and-Quality-Prediction-in-Fruits-)

**Attendance and payroll backend**

I built this for a client who ended up going with someone else, so it lives here now. Fingerprint clock-in (the scanner is simulated, the stored templates are AES-256 encrypted), break rules, overtime and night-shift hours, and an audit log that the database itself refuses to edit or delete.

[Repository](https://github.com/neuraldaniyal/biometric-attendance-payroll-system)

### How I work

I'm open about using AI tools. On client web projects I decide what gets built and how it's structured, write the specs, and then review and test what Claude writes. Right now that's how I'm building Mediview, a medical report review platform (Next.js, FastAPI, PostgreSQL, Docker).

Before that I spent two months as a Full Stack & AI/ML intern at Siberkoza, NASTP Rawalpindi, where I built the iOS side of a company app.

### Right now

Looking for my first full-time role in machine learning, computer vision or full-stack development. Based in Rawalpindi, happy to work remotely.

### Tools I use most

Python, PyTorch, FastAPI, SQLAlchemy, Swift and SwiftUI, Next.js, PostgreSQL, Docker, Git.

### Say hi

dani138244@gmail.com. I speak English, Urdu and Pashto.
