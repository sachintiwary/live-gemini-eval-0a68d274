# RGB Color Mixer

## Summary
RGB Color Mixer is a simple single-page web application that allows users to create a custom color by adjusting three sliders representing the Red, Green, and Blue components. As sliders are moved, the application dynamically updates a preview box to display the selected color and shows the corresponding hexadecimal color code.

## Setup
This application is a static HTML file. To use it:
1. Download or copy the entire code into a file named `index.html`.
2. Open the file in any modern web browser (such as Chrome, Firefox, Edge, or Safari).
3. Adjust the RGB sliders to see the color preview update in real-time, along with the hexadecimal code.

## Code Explanation
The code is composed of an HTML structure with embedded CSS and JavaScript:

- **HTML Elements**:
  - Three sliders (`<input type="range">`) for Red, Green, and Blue, each labeled and displaying current values.
  - A color preview box (`<div id="colorPreview">`) that shows the selected color.
  - A text element (`<div id="hexCode">`) that displays the hex code of the current color.

- **CSS Styling**:
  - Basic styling for layout, font, and visual appearance.
  - The color preview box has a fixed size and border.

- **JavaScript Functionality**:
  - Event listeners attached to each slider respond to `input` events.
  - The `updateColor()` function:
    - Reads current slider values.
    - Updates the displayed numerical values.
    - Sets the background color of the preview box using the `rgb()` format.
    - Converts RGB values to a hexadecimal string and updates the hex code display.

This setup ensures the color preview and hex code stay synchronized with user input, providing an interactive and intuitive experience.

## License
This project is licensed under the MIT License. See the LICENSE file for details.