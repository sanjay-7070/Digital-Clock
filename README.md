# Digital Clock

A digital clock that runs in the browser and shows your device's time in 12-hour format, over a background image.

## Features

- Shows hours, minutes and seconds with AM/PM
- Updates every second
- Two-digit formatting (for example, `09:05:07`)
- Frosted-glass style clock box over a background image

## Built with

- HTML
- CSS (Flexbox, `backdrop-filter`)
- JavaScript

## How to run

Download or clone this repository, then open `index.html` in your browser.

## Live Demo  _https://sanjay-7070.github.io/Digital-Clock/_

## Project structure

```
├── index.html    # Clock markup
├── style.css     # Background and clock styling
├── index.js      # Gets the time and updates the clock
├── spider.jpeg   # Background image
└── README.md
```

## What I learned

- Getting the current time with the `Date` object
- Converting 24-hour time to 12-hour time
- Formatting numbers with `padStart()`
- Repeating a function with `setInterval()`
- Centering content with Flexbox

## Ideas for improvement

- Make the background and font size fit different screens
- Add the date and day
- Add a 12/24-hour toggle

## Author

**Sanjay G**, BTech AI and Data Science, Panimalar Engineering College
