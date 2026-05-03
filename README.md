# plant_disease_detection
🌿 Plant Disease Detector (CNN-Based)

A deep learning web application that detects plant diseases from leaf images using a Convolutional Neural Network (CNN). Built with Flask + TensorFlow/Keras, this project helps identify diseases and provides treatment & prevention suggestions.

🚀 Features
🌱 Detects 15 plant disease classes
🧠 CNN-based image classification
📸 Upload or drag-and-drop leaf images
📊 Confidence score visualization
💊 Treatment recommendations
🛡️ Prevention tips
🎨 Attractive UI with animations
⚡ Fast and real-time predictions
🧪 Supported Plants & Diseases
🌶️ Pepper
Bacterial Spot
Healthy
🥔 Potato
Early Blight
Late Blight
Healthy
🍅 Tomato
Target Spot
Mosaic Virus
Yellow Leaf Curl Virus
Bacterial Spot
Early Blight
Late Blight
Leaf Mold
Septoria Leaf Spot
Spider Mites
Healthy
🏗️ Project Structure
plant-disease-detector/
│
├── app.py                      # Main Flask application
├── models/
│   ├── plant_disease_model_all.h5
│   ├── class_names_all.pkl
│   ├── plant_disease_model.h5
│   └── class_names.pkl
│
├── static/
│   └── uploads/               # Uploaded images
│
└── README.md
⚙️ Installation
1️⃣ Clone the repository
git clone https://github.com/your-username/plant-disease-detector.git
cd plant-disease-detector
2️⃣ Install dependencies
pip install -r requirements.txt

If you don’t have requirements.txt, install manually:

pip install flask tensorflow keras opencv-python numpy
▶️ Run the Application
python app.py

Then open in browser:

http://localhost:5000
🧠 Model Details
Architecture: CNN (Convolutional Neural Network)
Input Size: 64 x 64
Framework: TensorFlow / Keras
Output: Multi-class classification (15 classes)
📸 How to Use
Open the web app
Upload a leaf image (JPG/PNG)
Click "Analyze with CNN"
View:
Disease name
Confidence level
Treatment advice
Prevention tips
⚠️ Notes
Ensure model files are placed in the models/ directory
If no model is found, the app will fallback to demo predictions
Max image size: 10MB
💡 Future Improvements
📱 Mobile app version
🌍 Multi-language support
📊 Disease history tracking
☁️ Cloud deployment (AWS/Heroku)
🔍 Better model accuracy with larger dataset
🛠️ Tech Stack
Python
Flask
TensorFlow / Keras
OpenCV
HTML, CSS, JavaScript
🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

📜 License

This project is open-source and available under the MIT License.

👨‍💻 Author

Moksha.s Aradhya
