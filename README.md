Project Title : Real-Time-Facial-Expression-Recognition-and-Automatic-Photo-capture

Brief One Line Summary : This application does more than detect and classfiy faces. It also has an automatic photo capture feature bases on a class-matching condition.   

Overview : This project combines real-time camera streaming, face detection, and on-device deep learning inference directly on an Android phone without requiring an internet connection.
and also it's automatic photo capture when all detected faces satisfy the selected class-matching condition.

How It Works (Pipeline):
1. Live Camera Feed: Captures real-time video frames using CameraX.
2. Face Detection: Scans each frame to locate faces and extract their bounding box coordinates.
3. Face Cropping & Preprocessing: Crops each detected face from the camera frame, resizes it to the model's required input dimensions (e.g., 224x224), and applies pixel normalization.
4. On-Device Classification: Passes each cropped face into the custom .tflite model to predict the class label and confidence score.
5. UI Overlay: Draws bounding boxes around detected faces and displays the predicted label on screen in real time.

Key accomplishments:
1.Trained a four-class facial expression classifier using pretrained ConvNeXt Tiny and transfer learning on 19,278 images.
 Classes :  ['angry', 'happy', 'sad', 'surprise']
 
2.Converted the trained PyTorch model into TensorFlow Lite.

3.Validated TFLite predictions using Python.

4.Integrated the TFLite model into an Android application using Kotlin.

5.Implemented live camera-based face detection.

6.Implemented real-time face detection using Google ML Kit.

7.Cropped individual detected faces and performed on-device image classification.

8.Displayed predicted facial expression labels directly on detected faces.

9.Developed an automatic photo capture feature that captures a group photo when all detected faces have the same predicted class.

Tools and Technologies:
• Language: Kotlin / Python
• IDE: Android Studio
• Camera: Android Jetpack CameraX
• Face Detection: Google ML Kit Face Detection (or MediaPipe)
• Machine Learning Inference: TensorFlow Lite / LiteRT (ai-edge-litert)
• Model Training & Conversion: Python, PyTorch / TensorFlow, TFLite Converter 


Project Structure: 
app/
    src/main/
        assets/
            model.tflite         # Converted custom classification model
                             
            labels.txt           # Class names mapped to model outputs
        
        java/com/example/app/

            MainActivity.kt          # CameraX setup and permissions

            FaceAnalyzer.kt          # Frame analysis, face detection, and cropping

            Classifier.kt            # TFLite interpreter, preprocessing, and inference

            OverlayView.kt           # Draws bounding boxes and labels on screen

       AndroidManifest.xml           # # Camera permissions configuration

Screenshot Pictures:  
<img width="224" height="498" alt="screenshot_angry_face" src="https://github.com/user-attachments/assets/92e87a01-6245-4277-a83e-c4f40b34c420" />
<img width="224" height="498" alt="screenshot_happy_face" src="https://github.com/user-attachments/assets/4f27792c-6dc6-41b9-9e45-0817acd3c3d0" />
<img width="224" height="498" alt="screenshot_surprise_face" src="https://github.com/user-attachments/assets/a9bd34de-ddc5-47ac-aadf-b3c0aea9482c" />
<img width="224" height="498" alt="screenshot_sad_face" src="https://github.com/user-attachments/assets/ea91160a-0b52-498b-873a-bde7fa5324e3" />   
<img width="1080" height="2400" alt="Screenshot_happy_family" src="https://github.com/user-attachments/assets/f2573d52-71dd-4fd0-97f9-89f5b77f3c75" />


Screenshot Video:  


https://github.com/user-attachments/assets/6a254468-caca-4613-b65f-c72d95cd3408


https://github.com/user-attachments/assets/d0bda31f-d890-4bf9-90bf-dfcd063ab39e













Author & Contact : 
Sangeeta Chouhan 
Email : sangeetachouhan091@gmail.com
linkedin Profile : https://www.linkedin.com/in/sangeeta-chouhan-07b70219b/
# [My linkedin profile]( https://www.linkedin.com/in/sangeeta-chouhan-07b70219b/)
