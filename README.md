# Image to Excel Data Extraction

This project is designed to take an image of a table (like an invoice or a report) and convert it into a structured Excel spreadsheet. The idea is to automate the tedious task of manually typing data from scanned documents.

It uses Python with computer vision (OpenCV) to "see" the table structure and Optical Character Recognition (OCR) to "read" the text inside.

## Project Structure

Here is how the folders and files are organized:

- **`input_images/`**: This is where you place the images you want to process. currently, it contains `invoice2.jpg` as our test case.
- **`output_excel/`**: The generated Excel files will be saved here. Look for `reconstructed_table.xlsx` after running the code.
- **`image_extraction.ipynb`**: The main Jupyter Notebook containing all the logic. It walks through the process step-by-step with explanations.
- **`main.py`**: A placeholder script if you prefer running this as a standard Python program in the future.
- **`requirements.txt`**: Lists the Python libraries needed to run the project.

## How It Works

The process is broken down into a few logical steps within the notebook:

1.  **Image Preprocessing**: We start by cleaning up the image—converting it to grayscale, removing noise (grain), and boosting the contrast so the lines stand out.
2.  **Grid Detection**: The code searches for horizontal and vertical lines to understand the table's skeleton.
3.  **Cell Isolation**: Once the grid is found, we identify every individual "box" or cell in the table.
4.  **Text Extraction (OCR)**: This is the core part. We look at each cell individually and use Tesseract OCR to read the text. We apply some strict filters here to ignore random noise or scribbles, ensuring we only capture real text.
5.  **Reconstruction**: Finally, we take all that text and piece the table back together mathematically, saving it as a clean Excel file.

## Getting Started

1.  Make sure you have the dependencies installed:
    ```bash
    pip install -r requirements.txt
    ```
2.  You will also need **Tesseract OCR** installed on your system (e.g., `brew install tesseract` on Mac).
3.  Open `image_extraction.ipynb` and run the cells to see the magic happen.

That's it. Simple, structured data extraction.
