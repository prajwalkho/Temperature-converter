# Temperature Converter

A lightweight, responsive temperature converter built with plain HTML, CSS, and JavaScript. Convert a value between Celsius, Fahrenheit, and Kelvin, with input validation and absolute-zero checks.

## Features

- Converts from Celsius, Fahrenheit, or Kelvin to all three units at once
- Validates empty, non-numeric, and below-absolute-zero values
- Shows results to two decimal places
- Works on desktop and mobile screens
- No dependencies or build step required

## Run locally

Open [`outputs/index.html`](outputs/index.html) in a web browser. The app is self-contained, so no server or installation is needed.

## Conversion formulas

The converter uses Celsius as its common reference:

- Fahrenheit = Celsius × 9/5 + 32
- Kelvin = Celsius + 273.15
- Celsius = (Fahrenheit − 32) × 5/9
- Celsius = Kelvin − 273.15

Absolute zero is −273.15 °C, −459.67 °F, or 0 K.
