# PDF Text, Image & OCR Toolkit

A small set of Python utilities for inspecting installed PDF/OCR libraries, extracting text and embedded images from PDFs, and running Tesseract OCR on scanned PDFs or images.

## Files

| File | Purpose |
| --- | --- |
| `explore.py` | Prints installed versions and `dir(...)` attributes for `pypdf`, `PIL` (Pillow), and `pytesseract`, and checks for the `tesseract` binary. |
| `pytext.py` | Extracts page-by-page text from a PDF using `pypdf` and unescapes HTML entities (`&lt;`, `&gt;`, `&amp;`). Defaults to `DSA_Midterm_Reexam_Cpp14_Code_Pack.pdf`. |
| `pyimages.py` | Extracts embedded images from a PDF into `extracted_images/` using `pypdf` and `PIL.Image`. |
| `pyocr.py` | Renders PDF pages with `pymupdf` (or opens an image file directly) and runs OCR using `pytesseract` + `tesseract`. |
| `requirements.txt` | Python package dependencies (`pypdf`, `pillow`, `pytesseract`, `pymupdf`). |
| `DSA_Midterm_Reexam_Cpp14_Code_Pack.pdf` | Sample 10-page text PDF used as the default input. |

## Prerequisites (macOS)

Install the Tesseract OCR binary via Homebrew (required for `pyocr.py`):

```zsh
brew install tesseract
```

Install the Python dependencies:

```zsh
python3 -m pip install -r requirements.txt
```

## Usage

Run any script from the repository directory. If no file path argument is passed, `pytext.py`, `pyimages.py`, and `pyocr.py` default to `DSA_Midterm_Reexam_Cpp14_Code_Pack.pdf`.

```zsh
# 1. Check installed package versions and Tesseract availability
python3 explore.py

# 2. Extract text from a digital PDF
python3 pytext.py
python3 pytext.py /path/to/your/file.pdf

# 3. Extract embedded images from a PDF (saved to extracted_images/)
python3 pyimages.py
python3 pyimages.py /path/to/your/file.pdf

# 4. Run OCR on a scanned PDF or standalone image
python3 pyocr.py
python3 pyocr.py /path/to/your/scanned.pdf
python3 pyocr.py /path/to/your/image.png
```
