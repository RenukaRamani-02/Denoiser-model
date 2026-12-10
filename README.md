# 🔊 Audio Denoising Using Deep Learning

---

## 🎧 Project Overview

This project demonstrates audio noise reduction using the pretrained **DNS64 denoising model** available through the Facebook Research `denoiser` Python package.

It loads a noisy audio sample, prepares it for the model, performs inference, and plays both the original and denoised audio for comparison.

## 🎯 Objectives

- 🔹 Load a noisy audio sample.
- 🔹 Use a pretrained deep-learning audio denoising model.
- 🔹 Reduce background noise through model inference.
- 🔹 Compare original and denoised audio outputs.

## 🛠️ Technologies Used

- 🐍 **Python** – Programming language.
- 🔥 **PyTorch** – Deep learning framework.
- 🎵 **Torchaudio** – Audio processing.
- 🧠 **DNS64** – Pretrained denoising model.
- ☁️ **Google Colab** – Development environment.

## 🔄 Project Workflow

1. 📦 Install the required denoiser package.
2. 📚 Import PyTorch, Torchaudio and denoiser utilities.
3. 🎧 Download a sample noisy audio file.
4. 🧠 Load the pretrained DNS64 model.
5. ⚙️ Prepare the noisy audio for model inference.
6. 🚀 Run the denoising model.
7. 🔊 Play and compare the original and denoised audio.

## 💻 Requirements

- Python environment compatible with PyTorch and Torchaudio.
- Internet connection for package installation and sample audio download.
- GPU runtime recommended for the notebook as currently written.

## ⚙️ Installation and Execution

### ☁️ Using Google Colab

1. Upload `Denoiser_Example.ipynb` to Google Colab.
2. Select Runtime → Change runtime type → GPU.
3. Execute the notebook cells in order.
4. Listen to the noisy and denoised audio outputs.

### 💻 Using Local Environment

1. Install compatible PyTorch and Torchaudio versions.
2. Install the denoiser package.
3. Open the notebook in Jupyter.
4. Run all cells sequentially.

**Note:** For CPU execution, replace `.cuda()` with appropriate CPU device placement for both the model and audio tensors.

## 🔊 Expected Output

The notebook provides two audio outputs:

- 🎙️ **Input Audio:** Original noisy audio sample.
- ✨ **Denoised Audio:** Audio generated after applying the DNS64 model.

The two outputs can be played to observe the noise reduction effect.

## 🧠 Model Used – DNS64

The project uses the pretrained DNS64 model from the denoiser package.

```python
model = pretrained.dns64().cuda()
```

The model performs inference on the noisy audio sample to produce a denoised output.

## 📁 Project Structure

```text
Audio-Denoising/
│
├── Denoiser_Example.ipynb
│
└── README.md
```

## ⚠️ Limitations

- Uses a predefined example audio sample.
- Does not currently include an interactive audio upload interface.
- Does not calculate quantitative evaluation metrics such as PESQ or STOI.
- The current notebook assumes CUDA availability.

## 🙏 Acknowledgement

This project uses the pretrained audio denoising implementation provided by the Facebook Research Denoiser package.

---

⭐ **Audio Denoising Using Deep Learning – Noise Reduction Through Pretrained Model Inference.**
