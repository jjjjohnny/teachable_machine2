# teachable_machine2
Supervised learning

Here is a professionally structured `README.md` file based on your Teachable Machine model. Since the specific classes of your model (what it identifies) are private to the training session, I have included **placeholders** in brackets like `[Class Name]` for you to fill in.
<img width="278" height="132" alt="image" src="https://github.com/user-attachments/assets/9e95fa61-ef68-49e1-ab82-e50c9d6bdfb2" />

---

# Teachable Machine Image Classifier

This repository contains a custom image classification model trained using [Google's Teachable Machine](https://teachablemachine.withgoogle.com/). This model can be integrated into web applications, mobile apps, or physical projects using TensorFlow.js or Python.

## 🚀 Model Details

* **Model Type:** Image Classification
* **Model Link:** [https://teachablemachine.withgoogle.com/models/OcGGKXnt-/](https://teachablemachine.withgoogle.com/models/OcGGKXnt-/)
* **Classes:** * `[Class 1]` (e.g., Cat)
* `[Class 2]` (e.g., Dog)
* `[Class 3]` (e.g., No Object/Background)



## 🛠 Features

* **Real-time Recognition:** Designed to work via webcam for instant classification.
* **Web-Ready:** Exported as a TensorFlow.js model for easy browser integration.
* **Lightweight:** Optimized for performance even on low-powered devices.

## 💻 How to Use

### 1. Web Integration (JavaScript)

To use this model in a website, include the Teachable Machine library and use the following snippet:

```html
<div>Teachable Machine Image Model</div>
<button type="button" onclick="init()">Start</button>
<div id="webcam-container"></div>
<div id="label-container"></div>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>
<script type="text/javascript">
    const URL = "https://teachablemachine.withgoogle.com/models/OcGGKXnt-/";

    let model, webcam, labelContainer, maxPredictions;

    async function init() {
        const modelURL = URL + "model.json";
        const metadataURL = URL + "metadata.json";

        model = await tmImage.load(modelURL, metadataURL);
        maxPredictions = model.getTotalClasses();

        // Setup webcam
        const flip = true; 
        webcam = new tmImage.Webcam(200, 200, flip); 
        await webcam.setup(); 
        await webcam.play();
        window.requestAnimationFrame(loop);

        document.getElementById("webcam-container").appendChild(webcam.canvas);
        labelContainer = document.getElementById("label-container");
        for (let i = 0; i < maxPredictions; i++) {
            labelContainer.appendChild(document.createElement("div"));
        }
    }

    async function loop() {
        webcam.update();
        await predict();
        window.requestAnimationFrame(loop);
    }

    async function predict() {
        const prediction = await model.predict(webcam.canvas);
        for (let i = 0; i < maxPredictions; i++) {
            const classPrediction =
                prediction[i].className + ": " + prediction[i].probability.toFixed(2);
            labelContainer.childNodes[i].innerHTML = classPrediction;
        }
    }
</script>

```

### 2. Python Integration

If you have downloaded the `keras_model.h5` and `labels.txt` files, you can use the model locally:

```bash
pip install tensorflow pillow numpy

```

```python
from keras.models import load_model
from PIL import Image, ImageOps
import numpy as np

# Load the model
model = load_model('keras_model.h5', compile=False)
class_names = open('labels.txt', 'r').readlines()

# ... (standard Keras prediction code)

```

## 📂 Project Structure

* `model/`: Contains the exported model files (if downloaded).
* `index.html`: A simple demo page to run the model in a browser.
* `README.md`: Project documentation.

## ⚖️ Credits

* Trained by [Your Name/GitHub Username]
* Powered by [Google Teachable Machine](https://teachablemachine.withgoogle.com/)

---

### Would you like me to help you customize the HTML/CSS to give the demo a specific look?

By the way, to unlock the full functionality of all Apps, enable [Gemini Apps Activity](https://myactivity.google.com/product/gemini).
