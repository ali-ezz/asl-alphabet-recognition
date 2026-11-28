# ASL Alphabet Recognition

A Streamlit app that finds a hand in an image, video or webcam stream and predicts which American Sign Language (ASL) letter, A to Z, it shows.

![Confusion matrix of the InceptionV3 model on the 1,943 cropped test images from the training notebook: 1,935 correct and 8 single-image mistakes](docs/images/confusion-matrix-inceptionv3.svg)

*Redrawn from the data saved in the notebook output. It describes that notebook test set only, not webcam use.*

## What it does

MediaPipe locates the hand, the app crops and preprocesses it, and three Keras models (EfficientNetV2B3, InceptionV3 and ResNet50) classify the crop. The app combines their probabilities with weights and shows the predicted letter with a confidence score.

## Features

- **Image page:** upload an image or fetch one from a URL. Choose which models to use and their weights.
- Test-time augmentation, temperature scaling of the combined probabilities, and extra rotations of the crop when confidence is low.
- A note when the models disagree on look-alike letters (for example M, N, S and A).
- Optional Grad-CAM heatmap overlay. When a model-based heatmap is not available, the code can draw one from the hand landmarks instead, which does not show what the model looked at.
- **Video page:** upload `mp4`, `avi` or `mov`, predict frame by frame with the ensemble or one model, with optional temporal smoothing, and write an annotated video.
- **Live Camera page:** webcam recognition through `streamlit-webrtc`.
- **Model Comparison page:** loaded model details and reference tables written into the code.

## How it works

```mermaid
flowchart LR
    A[Image, video frame<br>or webcam frame] --> B[MediaPipe Hands<br>with fallback crops]
    B --> C[Crop and preprocess]
    C --> D[EfficientNetV2B3]
    C --> E[InceptionV3]
    C --> F[ResNet50]
    D --> G[Weighted average<br>of probabilities]
    E --> G
    F --> G
    G --> H[Letter and confidence]
```

The diagram shows ensemble mode. Test-time augmentation, temperature scaling, the look-alike note and the heatmap belong to the Image page.

## Setup and run

You need Python 3.10 to 3.12 (dependency resolution was checked for 3.11).

```bash
git clone https://github.com/ali-ezz/asl-alphabet-recognition.git
cd asl-alphabet-recognition
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p .streamlit
touch .streamlit/secrets.toml
streamlit run app.py
```

Run the app from the repository root, because it reads `class_names.json` from the current folder.

- `requirements.txt` holds the Python packages. It installs `tensorflow-cpu` on Linux and Windows and `tensorflow` on macOS.
- `packages.txt` lists system packages installed with `apt` on Linux hosts (OpenGL and X11 libraries). It is not a Python requirements file.

### Model download and `HF_TOKEN`

On first start the app downloads about 512 MB of model files from the public Hugging Face Space [ALI-ezz/train_asl_models-5](https://huggingface.co/spaces/ALI-ezz/train_asl_models-5) and caches them in the system temporary folder. See [models/README.md](models/README.md).

The app reads an optional token from Streamlit secrets. The secrets file created above can stay empty; the code expects it to exist. To use a token, add this line to `.streamlit/secrets.toml` and do not commit the file:

```toml
HF_TOKEN = "your-token"
```

## Results

These numbers come from the saved output of [the training notebook](notebooks/train-asl-models-4.ipynb), on 1,943 cropped test images made from a Kaggle ASL alphabet dataset.

| Model | Accuracy | Balanced accuracy |
| --- | --- | --- |
| EfficientNetV2B3 | 99.18 % | 99.13 % |
| ResNet50 | 98.97 % | 98.86 % |
| InceptionV3 | 99.59 % | 99.53 % |

- They are single-model results. The notebook output does not give a result for the app's ensemble.
- The notebook run loaded models trained earlier and did not retrain them.
- The notebook code can take test images from the same folder as the training images. Its exclusion list (`images[:saved_count]`) can miss training files when MediaPipe skips some images. **Independence of the test images from the training frames is not verified.**
- **Accuracy on real webcam input is not verified.**

## What was checked, and what is not verified

Checked:

- `app.py` compiles with `python3 -m py_compile`.
- `requirements.txt` resolves for Python 3.11 on Linux x86-64, Windows x86-64 and macOS 14 or later on arm64 (resolution only, nothing installed).
- The three model files are listed in the Hugging Face Space.
- The confusion matrix totals match the notebook's 99.59 % for InceptionV3.

Not verified:

- Installing the packages and running the app.
- That the model files in the Space are the same files the notebook evaluated.
- The system package list on current Linux releases.
- The notebook was not re-run; it uses Kaggle paths.

## Limitations

- Predicts single letters from single frames. J and Z involve movement in ASL, which a still image does not capture.
- Does not translate words or sentences.
- The image URL box makes the server fetch whatever address is entered. Do not expose the app publicly without restricting it.
- The live camera uses a public STUN server and may not connect on some networks.

## Project structure

```text
app.py             Streamlit app
class_names.json   The 26 letter labels
requirements.txt   Python packages
packages.txt       apt system packages
models/            Where the model files come from
notebooks/         Training and evaluation notebook
docs/              Team documents, diagrams and images
```

## Team and data

Team project. Contributors in the commit history: [ali-ezz](https://github.com/ali-ezz), Ahmedbakr78, Ahmed-Sabry (Ahmed Sabry Hamza Hekal), ahmedsameh22332 and Abdelrahman Badawy.

Data: the notebook reads a Kaggle ASL alphabet dataset (`aslamerican-sign-language-aplhabet-dataset`). The dataset is not included here and keeps its own terms.

## License

MIT. See [LICENSE](LICENSE).
