# Python Calculator

A simple, elegant web-based calculator built with Python Flask.

## Features

- Basic arithmetic operations (+, −, ×, ÷)
- Decimal number support
- Keyboard support (numbers, operators, Enter to calculate, Backspace to delete, Escape to clear)
- Error handling
- Responsive design with modern UI

## Prerequisites

- Python 3.7+
- pip (Python package manager)

## Setup & Run

1. **Navigate to the project directory:**
   ```bash
   cd /Users/amar/Snek
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   python app.py
   ```

4. **Open in your browser:**
   - Navigate to `http://localhost:5000`
   - The calculator should load and be ready to use

## Usage

### Using the Mouse
- Click number buttons to enter numbers
- Click operator buttons (+, −, ×, ÷) for operations
- Click "=" to calculate the result
- Click "AC" to clear all
- Click "DEL" to delete the last character

### Using the Keyboard
- **Numbers**: 0-9
- **Operators**: +, −, ×, ÷
- **Calculate**: Press Enter
- **Delete**: Press Backspace
- **Clear**: Press Escape
- **Decimal**: Press .

## Example Calculations

- `5 + 3 = 8`
- `10 × 4 = 40`
- `20 ÷ 4 = 5`
- `7.5 + 2.5 = 10`

## Notes

- The calculator runs on `http://localhost:5000` by default
- Press Ctrl+C in the terminal to stop the server
- The application runs in debug mode, so it will auto-reload on code changes
