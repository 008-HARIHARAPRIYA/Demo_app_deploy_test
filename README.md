# Simple Calculator

A basic web-based calculator application designed for performing standard arithmetic operations.

## Features

*   **Display Input/Output:** Shows numerical input and calculation results in a dedicated display area.
*   **Number Input:** Allows input of digits (0-9) and a decimal point.
*   **Arithmetic Operations:** Supports addition (+), subtraction (-), multiplication (*), and division (/).
*   **Clear Functionality:** Provides a 'C' button to clear the display.
*   **Result Calculation:** Computes the result of the entered mathematical expression.
*   **Basic Error Handling:** Displays "Error" if an invalid mathematical expression is entered during calculation.

## Technology Stack

*   **HTML5:** Provides the structure and content of the web page.
*   **CSS3:** Styles the calculator's appearance, including layout, colors, and responsive design.
*   **JavaScript:** Implements the interactive logic for button clicks and calculations.

## File Structure Overview

```
.
├── index.html
├── script.js
└── style.css
```

*   `index.html`: The main entry point of the application, containing the HTML structure of the calculator.
*   `script.js`: Contains all the JavaScript functions responsible for the calculator's logic and interactivity.
*   `style.css`: Defines the visual styling for the calculator interface.

## How to Run

To run this simple calculator:

1.  Save the three files (`index.html`, `script.js`, and `style.css`) into the same directory on your local machine.
2.  Open the `index.html` file in any modern web browser (e.g., Chrome, Firefox, Safari, Edge).

The calculator interface will load, and you can begin using it immediately.

## Code Highlights and Important Components

### `index.html`

This file sets up the user interface:

*   **Calculator Structure:** A `div` with the class `calculator` acts as the main container.
*   **Display Input:** An `<input type="text" id="display" disabled>` element is used to show input and results. It's `disabled` to prevent direct text input from the keyboard.
*   **Buttons Grid:** A `div` with the class `buttons` arranges all the calculator buttons using CSS Grid.
*   **`onclick` Attributes:** Each button uses an `onclick` attribute to trigger JavaScript functions (`appendValue`, `clearDisplay`, `calculateResult`) defined in `script.js`.

### `script.js`

This file provides the core functionality:

*   **`display` Element Reference:**
    ```javascript
    let display = document.getElementById("display");
    ```
    This line gets a reference to the calculator's display input field.
*   **`appendValue(value)` function:**
    ```javascript
    function appendValue(value) {
        display.value += value;
    }
    ```
    Appends the clicked button's `value` (e.g., '7', '+', '.') to the current content of the display.
*   **`clearDisplay()` function:**
    ```javascript
    function clearDisplay() {
        display.value = "";
    }
    ```
    Resets the display to an empty string, effectively clearing it.
*   **`calculateResult()` function:**
    ```javascript
    function calculateResult() {
        try {
            display.value = eval(display.value);
        } catch (error) {
            display.value = "Error";
        }
    }
    ```
    Attempts to evaluate the mathematical expression currently in the `display.value` using JavaScript's built-in `eval()` function. If the expression is invalid, it catches the error and displays "Error".

### `style.css`

This file ensures the calculator looks presentable:

*   **Centering:** The `body` styles use `display: flex`, `justify-content: center`, and `align-items: center` to center the calculator vertically and horizontally on the page.
*   **`.calculator` Styling:** Defines the background, padding, rounded corners, and shadow for the main calculator body.
*   **`#display` Styling:** Styles the input field with appropriate width, height, font size, text alignment, and borders.
*   **`.buttons` Grid:**
    ```css
    .buttons {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 8px;
    }
    ```
    Uses CSS Grid to create a responsive 4-column layout for the buttons with a consistent gap.
*   **Button Styling:** Styles individual buttons with padding, font size, background, and adds a hover effect for better user feedback.

## Usage Examples

1.  **Perform an Addition:**
    *   Click `1`.
    *   Click `+`.
    *   Click `2`.
    *   Click `=`.
    *   The display will show `3`.

2.  **Clear the Display:**
    *   Enter any numbers or operators.
    *   Click `C`.
    *   The display will become empty.

3.  **Handle an Error:**
    *   Click `5`.
    *   Click `/`.
    *   Click `/` again (creating an invalid expression).
    *   Click `=`.
    *   The display will show `Error`.