# ASCII-ART-IMAGE-FOR-Marques-Brownlee
# MKBHD Hard-Coded ASCII Art Generator 🎨

A Python project that generates a portrait of Marques Brownlee (MKBHD) using ASCII characters. Unlike standard converters that process image files, this project creates art using **pure algorithmic logic** and a manually defined coordinate system.

## 📖 About The Project

This is an educational project demonstrating how images can be represented as a grid of data. Instead of importing an external image, the visual data is "hard-coded" directly into the Python script.

The program creates a grid (26 rows × 50 columns) and uses conditional logic (`if-elif`) to determine exactly which character (`@`, `#`, `+`, etc.) should appear at specific coordinate points (Row, Column) to form the face.

### Key Features
* **Zero Dependencies:** Runs on standard Python (no `pip install` required).
* **Manual Mapping:** Demonstrates coordinate systems by manually mapping pixels to text.
* **Lightweight:** The entire image generation is contained in a single function.

## 🚀 Getting Started

### Prerequisites
You only need Python installed on your machine.
* Check your Python version:
    ```bash
    python --version
    ```

### Installation
1.  Clone the repository:
    ```bash
    git clone [https://github.com/your-username/mkbhd-ascii-art.git](https://github.com/your-username/mkbhd-ascii-art.git)
    ```
2.  Navigate to the project folder:
    ```bash
    cd mkbhd-ascii-art
    ```

### How to Run
Run the script directly from your terminal:
```bash
python ascii_art.py

💻 How It Works
The code uses a nested loop structure to draw the image line by line:

The Grid: A loop iterates through the Height (Y-axis), and an inner loop iterates through the Width (X-axis).

Coordinate Logic: For every position, the script checks specific conditions:

Python

# Example Logic
if row == 0:
    if 18 <= column <= 25: char = "@" # Draw hair at the top center
String Concatenation: It builds the row string using line += char and prints it once the row is complete.
