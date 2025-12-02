# Manga Comic Website Walkthrough

This document outlines the steps taken to build your animated Manga/Comic-style website and how to run it.

## 1. Project Setup
- **Framework**: Vite + React for a fast, modern web application.
- **Styling**: Vanilla CSS with custom utility classes for maximum control over the comic aesthetic (borders, speech bubbles, halftones).
- **Animations**: `framer-motion` for dynamic panel entrances and speech bubble pop-ups.

## 2. Design Features
- **Comic Aesthetic**:
  - **Fonts**: 'Bangers' for sound effects and titles, 'Comic Neue' for dialogue.
  - **Visuals**: Thick black borders, drop shadows, and halftone background patterns.
  - **Colors**: Vibrant comic book colors (Cyan, Magenta, Yellow) paired with high-contrast black and white.
- **Interactive Elements**:
  - **Scroll Animations**: Panels slide in and speech bubbles pop up as you scroll.
  - **Hover Effects**: Images start in grayscale (manga style) and burst into full color on hover.
  - **Sound Effects**: "BOOM!", "WHOOSH!", etc., appear with dynamic animations.

## 3. Content Structure
The site is structured as a vertical scrolling comic book:
- **Title Page**: "THE CHRONICLES OF KANDP" with a call to action.
- **Panel 1 (The Journey)**: Intro scene with the first photo.
- **Panel 2 (The Glitch)**: Building tension with the second photo.
- **Panel 3 (Discovery)**: A twist in the story with the third photo.
- **Panel 4 (Transform)**: The climax with the fourth photo.

## 4. How to Run
The development server is currently running. You can view the site at:
**http://localhost:5173/**

If you need to restart the server:
1. Open a terminal in `e:\web-009`.
2. Run `npm run dev`.
