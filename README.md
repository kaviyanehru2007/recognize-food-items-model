This project focuses on building a deep learning model that can accurately recognize food items from images and estimate their calorie content.
It helps users make informed dietary choices and track food intake using computer vision.
This project was developed as part of Task-05 during the Prodigy Infotech Internship. Dataset
Dataset Name: Food-101
Source: Kaggle
Link: https://www.kaggle.com/dansbecker/food-101
Dataset Structure
Copy code

food-101/
├── images/
│   ├── apple_pie/
│   ├── burger/
│   ├── pizza/
│   ├── sushi/
│   └── ...
└── meta/
Contains 101 food categories
Each class has 1000 images
 Technologies Used
Python
TensorFlow / Keras
NumPy
Matplotlib
Pandas
 Model Architecture
 Transfer Learning (MobileNetV2)
Pretrained on ImageNet
Faster training and better accuracy
Custom dense layers added for classification
 Calorie Estimation
Uses a lookup dictionary mapping food items to average calorie values
Calories are approximate and for educational use
 Project Workflow
Load Food-101 dataset
Preprocess images (resize & normalize)
Split dataset into training and validation sets
Train MobileNetV2-based CNN
Predict food category from input image
Estimate calorie content based on predicted food
 Installation
Install required dependencies using:
Copy code
Bash
pip install tensorflow keras numpy matplotlib pandas
 How to Run
Download and extract the Food-101 dataset
Place the dataset folder in the project directory
Run the training script:
Copy code
Bash
python food_recognition.py
Test prediction on an image:
Copy code
Python
predict_food_and_calories("sample_food.jpg")
Future Enhancements
Portion size estimation
Nutrition breakdown (protein, fat, carbs)
Real-time food recognition
Mobile or web application integration
 Conclusion
This project demonstrates the use of deep learning and transfer learning for real-world applications like diet tracking and health monitoring.
It highlights the power of CNNs in image classification tasks.
