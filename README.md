# SignifyAI – Arabic Sign Language Recognition

## Project Overview
SignifyAI is a Deep Learning project designed to recognize Arabic Sign Language gestures from video input.

The system analyzes video frames and predicts the corresponding sign from 12 supported classes.

## Model Architecture
The project uses a hybrid Deep Learning architecture combining:

- **MobileNetV2:** Extracts visual features from video frames.
- **TimeDistributed:** Applies the feature extraction network to each frame.
- **BiLSTM:** Learns temporal patterns and relationships between frames.
- **Dropout:** Helps reduce overfitting.
- **Dense + Softmax:** Produces the final classification across 12 classes.

## Main Components
- Video preprocessing and frame extraction.
- Deep Learning model training.
- Video-based sign recognition.
- Gradio user interface.
- SQLite database for storing prediction history.
- Dashboard for viewing prediction statistics.

## Project Files
- `Final_Signify_Ai.ipynb`: Main model and training notebook.
- `Final_Ui.ipynb`: User interface and prediction notebook.
- `Ai_Project.pptx`: Project presentation.

## Technologies Used
- Python
- TensorFlow / Keras
- MobileNetV2
- BiLSTM
- OpenCV
- Gradio
- SQLite
- Jupyter Notebook

## Disclaimer
This project is developed for educational and academic purposes. Its predictions should not be considered a certified translation or a clinically validated system.
