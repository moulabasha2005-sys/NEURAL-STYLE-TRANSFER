# NEURAL-STYLE-TRANSFER

COMPANY : CODTECH IT SOLUTIONS
NAME : PEDDINTI MOULA BASHA
INTERN ID : CT12DR2922
DOMAIN : ARTIFICIAL INTELLIGENCE
DURATION : 12 WEEKS
MENTOR : NEELA SANTHOSH KUMAR

🧠 1. Introduction

Neural Style Transfer (NST) is a deep learning technique that merges two images:

🖼 Content Image → The structure and objects of the image

🎨 Style Image → Artistic patterns, textures, and color schemes

The output is a new image that preserves the content of the original photograph while adopting the artistic style of another image.

This project demonstrates how Convolutional Neural Networks (CNNs) can be applied to creative AI tasks.

🔬 2. Technical Background

Neural Style Transfer was first introduced in 2015 by researchers from:

Google

The core idea is based on:

Extracting Content Features

Extracting Style Features (Gram Matrix representation)

Minimizing:

Content Loss

Style Loss

Total Variation Loss

The pretrained model used in this project is from:

TensorFlow Hub

The architecture is inspired by deep CNN networks similar to:

Google Brain research models.

⚙️ 3. Implementation Details
Step 1: Install Dependencies

TensorFlow

TensorFlow Hub

Matplotlib

NumPy

Pillow

Step 2: Image Preprocessing

Images are resized to 512×512

Pixel values normalized between 0 and 1

Converted into tensors

Step 3: Load Pretrained Model

We use the pretrained arbitrary image stylization model from TensorFlow Hub.

Step 4: Apply Style Transfer

The model processes:

Stylized Image = Model(Content Image, Style Image)
Step 5: Save Output

The final stylized image is saved as:

stylized_output.jpg
📂 4. Project Structure
Neural_Style_Transfer/
│
├── neural_style_transfer.ipynb
├── content.jpg
├── style.jpg
├── stylized_output.jpg
└── README.md
▶️ 5. How to Run (Google Colab)

Open Google Colab.

Paste the provided complete code.

Run the cell.

Upload:

Content Image (Photograph)

Style Image (Artwork)

Download the generated stylized image.

No local installation required.

🖼 6. Sample Use Cases

Neural Style Transfer can be used in:

Artistic photo editing

Mobile photo filter apps

Graphic design tools

Social media creative filters

Digital art generation

AI-based creative industries

📊 7. Results

The model successfully:

✔ Preserves object structure
✔ Transfers artistic texture and brush strokes
✔ Produces high-resolution stylized outputs
✔ Executes quickly using pretrained weights

Execution time depends on hardware (CPU/GPU).

🎯 8. Learning Outcomes

Through this project, the following concepts were understood:

Convolutional Neural Networks (CNNs)

Feature extraction

Transfer learning

Image preprocessing

TensorFlow model loading

Practical AI deployment in Google Colab

🚀 9. Advantages of This Approach

No need to train from scratch

Fast execution

High-quality stylization

Efficient memory usage

Beginner-friendly implementation

⚠️ 10. Limitations

Pretrained model limits style flexibility

High-resolution images increase computation time

Results depend on style image quality

🔮 11. Future Improvements

Implement custom VGG19-based style transfer

Add adjustable style intensity slider

Build a web application interface

Deploy using Streamlit or Flask

Enable real-time webcam stylization

📜 12. Conclusion

This project demonstrates the power of deep learning in creative AI applications. Neural Style Transfer effectively merges artistic patterns with real-world photographs using pretrained convolutional neural networks.

The implementation is efficient, scalable, and suitable for real-world deployment.

This project successfully fulfills the internship task requirements assigned by CODTECH.























