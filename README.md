# Excel to CSV Converter

A simple Python script to convert Excel files (`.xls`, `.xlsx`) to `.csv` format using `pandas`, `xlrd`, and `openpyxl`.

## Features
- Detects all `.xls` and `.xlsx` files in the directory.
- **Multiple Sheets Support**: Converts every sheet in the Excel file into a separate CSV.
- **Output Organization**: Saves all converted files in an `output/` folder.
- Error handling for processing errors.

## Prerequisites
- Python 3.x
- `pip` (Python package installer)

## Installation

1.  **Clone or download** this repository.
2.  **Create a virtual environment** (optional but recommended):
    ```bash
    python -m venv venv
    ```
3.  **Activate the virtual environment**:
    - **Windows**: `.\venv\Scripts\activate`
    - **Linux/Mac**: `source venv/bin/activate`
4.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Place your Excel files (`.xls` or `.xlsx`) in the project directory.
2.  Run the script:
    ```bash
    python convert_excel_to_csv.py
    ```
3.  The converted files will be saved in the `output/` directory, named as `Filename_SheetName.csv`.

## License
MIT
