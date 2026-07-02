# imagetotext
# Image Text Extraction using OCR (Tesseract)

A Python-based Optical Character Recognition (OCR) project that extracts text from images using **Tesseract OCR**, **OpenCV**, and **Pytesseract**. The project also performs image preprocessing and visualizes the image's color distribution to improve OCR performance.

---

## 📌 Features

- Load and process images using OpenCV
- Resize images for better OCR accuracy
- Display images using Matplotlib
- Visualize RGB color distribution with histograms
- Convert images to grayscale and apply thresholding
- Extract text using Tesseract OCR
- Save extracted text into a `.txt` file

---

## 🛠️ Technologies Used

- Python 3
- OpenCV
- Pytesseract
- Tesseract OCR
- Matplotlib
- NumPy

---

## 📂 Project Structure

```
OCR-Image-Text-Extraction/
│── image_text_extraction.py
│── Screenshot-Lonicera-Morrowi.png
│── extracted_text.txt
│── README.md
```

---

## 🚀 How It Works

1. Load the input image.
2. Resize the image for improved OCR accuracy.
3. Display the processed image.
4. Generate RGB color histograms.
5. Convert the image to grayscale.
6. Apply binary thresholding.
7. Extract text using Tesseract OCR.
8. Save the extracted text to a text file.

---

## 📊 Workflow

```
Input Image
      │
      ▼
Resize Image
      │
      ▼
Display Image
      │
      ▼
Color Histogram
      │
      ▼
Grayscale Conversion
      │
      ▼
Binary Thresholding
      │
      ▼
Tesseract OCR
      │
      ▼
Extracted Text
      │
      ▼
Save as TXT File
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/OCR-Image-Text-Extraction.git
```

Move into the project folder:

```bash
cd OCR-Image-Text-Extraction
```

Install dependencies:

```bash
pip install opencv-python matplotlib numpy pytesseract
```

Install **Tesseract OCR** on your system and configure its path if required.

Run the project:

```bash
python image_text_extraction.py
```

---

## 📊 Output

- Displays the resized image.
- Shows RGB color histogram.
- Extracts text from the image.
- Saves the extracted text into `extracted_text.txt`.

---

## 🎯 Learning Outcomes

This project helped me understand:

- Optical Character Recognition (OCR)
- Image preprocessing techniques
- Image scaling and thresholding
- Color histogram visualization
- Text extraction from images
- Working with OpenCV and Tesseract OCR
- File handling in Python

---

## 🚀 Future Improvements

- Support multiple image formats
- Batch OCR processing
- GUI using Tkinter
- PDF text extraction
- Automatic image enhancement
- Handwritten text recognition
- Deep Learning-based OCR (EasyOCR/TrOCR)

---

## 👨‍💻 Author

**Anuj**

AI/ML Enthusiast | Python Developer | Machine Learning Learner

---

⭐ If you like this project, don't forget to Star the repository!
