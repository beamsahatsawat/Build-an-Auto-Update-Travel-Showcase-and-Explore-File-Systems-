# Auto-Update Travel Showcase

## Overview
This project is a simple travel showcase web application built for a previous homework assignment. It demonstrates basic file system exploration and auto-updating features using PHP.

## Features
- Displays travel images and descriptions from the `images/` folder
- Auto-updates content when new images or text files are added
- Simple, clean design using CSS

## File Structure
```
index.php           # Main PHP file for the web app
images/             # Contains travel images (.jpg) and descriptions (.txt)
styles/simple.css   # CSS styles for the page
```

## How It Works
- The `index.php` script scans the `images/` directory for `.jpg` and `.txt` files.
- Each image is displayed with its corresponding description (from the `.txt` file with the same name).
- Adding new images and text files to the `images/` folder will automatically update the showcase.

## Usage
1. Place your travel images (JPG) and descriptions (TXT) in the `images/` folder.
2. Open `index.php` in a local PHP server (e.g., XAMPP, WAMP, or built-in PHP server).
3. Visit the page in your browser to view the travel showcase.

## Example
- `images/IMG_0933.jpg` and `images/IMG_0933.txt` will be shown together.

## License
This project was created for educational purposes as part of a homework assignment.
