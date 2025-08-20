Face Recognition and Analysis using face-api.js

This project is a web-based real-time face recognition and analysis system built with face-api.js
. It uses the webcam to detect faces and provides additional features like:

Face Detection

Facial Landmarks (68-point model)

Facial Expressions (happy, sad, angry, etc.)

Age and Gender Prediction

🚀 Features

Detects multiple faces in real-time.

Draws bounding boxes and facial landmarks on a live video stream.

Estimates age and gender for each detected face.

Recognizes facial expressions (happy, sad, neutral, Disgusting etc.).

Works directly in the browser without any server-side processing.

📂 Project Structure
├── index.html       # Main HTML file  
├── script.js        # JavaScript logic for face detection and analysis  
├── style.css        # Styling for the UI  
├── face-api.min.js  # face-api.js library (minified)  
├── face-api.js      # face-api.js source (unminified)  
├── face-api.js.map  # Source map  
└── models/          # Pre-trained models (to be downloaded separately)  

⚙️ Installation & Setup

Clone the repository

git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name


Download the pre-trained models

Download models from face-api.js models repo
.

Place the model files inside a folder named models in your project root.

Run the project

Simply open index.html in a modern browser (Chrome/Edge/Firefox).

Allow camera permissions when prompted.

🖼️ Usage

Open the app in your browser.

The webcam will start automatically.

Bounding boxes, age, gender, landmarks, and expressions will appear on detected faces in real-time.

📸 Demo Screenshot


<img width="1910" height="866" alt="Screenshot 2025-08-20 141306" src="https://github.com/user-attachments/assets/aeda056c-9cca-41c1-a2e2-1704b65a1e83" />

<img width="1813" height="802" alt="Screenshot 2025-08-20 141313" src="https://github.com/user-attachments/assets/10870f25-d8ba-4208-9e27-4d62837bf23d" />

<img width="1911" height="835" alt="Screenshot 2025-08-20 141320" src="https://github.com/user-attachments/assets/9d6b6eb9-f80a-4067-9b98-b1a27a28575d" />

<img width="1919" height="865" alt="Screenshot 2025-08-20 141345" src="https://github.com/user-attachments/assets/619dee89-ce5f-4848-b316-867ab3b7c96b" />

<img width="1915" height="853" alt="Screenshot 2025-08-20 141405" src="https://github.com/user-attachments/assets/55b566e6-e46e-4360-9c05-e7ca7d92459f" />


🛠️ Technologies Used

JavaScript (ES6)

HTML5 / CSS3

face-api.js

WebRTC (getUserMedia API)

📌 Notes

Works best in good lighting conditions.

Requires a webcam and browser support for WebRTC.

Age prediction may vary ±5 years depending on model accuracy.
