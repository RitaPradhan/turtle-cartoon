

#  Cartoon Drawing Using Python Turtle

This project uses Python’s **Turtle graphics module** to draw a **detailed cartoon character** programmatically.
The cartoon is created by combining shapes such as eyes, mouth, cheeks, ears, hair, and a cap using precise turtle movements.

---

##  Overview

The program demonstrates advanced use of the Turtle module by organizing the drawing into reusable functions within a class.
Each facial feature is drawn step-by-step to form a complete cartoon illustration.

---

##  Features

* Object-oriented design using a `Cartoon` class
* Detailed cartoon face drawing
* Modular functions for each facial feature
* Smooth and fast rendering
* Custom screen size and title

---

##  Technologies Used

* Python
* Turtle Graphics (built-in module)

---

##  Requirements

* Python 3.x
* Turtle module (comes pre-installed with Python)

> No external libraries required.

---

##  Usage

1. Run the script:

```bash
python cartoon.py
```

2. A Turtle graphics window will open and automatically draw the cartoon.

---

##  How It Works

1. Initializes the Turtle screen and turtle object
2. Uses helper functions to move the turtle (`meme`)
3. Draws individual facial features:

   * Eyes
   * Mouth
   * Cheeks
   * Ears
   * Hair
   * Cap (Topi)
4. Combines all features to form a complete cartoon

---

##  Class Structure

| Method           | Description                |
| ---------------- | -------------------------- |
| `draw_eye()`     | Draws cartoon eyes         |
| `draw_mouth()`   | Draws mouth with shading   |
| `draw_cheek()`   | Draws cheek blush          |
| `draw_ear()`     | Draws ears                 |
| `draw_hair()`    | Draws hair                 |
| `draw_topi()`    | Draws cap                  |
| `draw_cartoon()` | Assembles the full cartoon |

---

##  Notes & Limitations

* Drawing may take a few seconds due to complexity
* Screen resolution may vary on different systems
* Turtle window must be closed manually

---


