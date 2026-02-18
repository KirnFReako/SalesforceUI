# Salesforce UI Clone Project

A modern, responsive recreation of the Salesforce landing page interface. This project focuses on clean layout structure, premium aesthetics, and fixing common CSS/HTML architectural issues.

## 🚀 Recent Accomplishments & Fixes

We have transformed a basic HTML structure into a professional-grade UI. Here is a breakdown of what was implemented:

### 1. Structural Fixes & Layout Architecture
*   **Fixed Page Visibility**: Resolved an issue where "Page 2" was hidden due to incorrect nesting inside a fixed-position header.
*   **Flexbox Debugging**: Fixed the navigation bar where items were not aligning horizontally. The cause was identified as a "nesting mismatch" where items were wrapped in a non-flex div.
*   **Fixed Header Management**: Implemented a `#fakeheader` system to ensure page content starts below the navigation bar without being overlapped.

### 2. Premium Design & Styling
*   **Design System**: Implemented a Salesforce-inspired color palette (Salesforce Blue `#00A1E0`, Midnight Blue, and Soft Whites).
*   **Typography**: Integrated modern sans-serif fonts and adjusted weights for a professional feel.
*   **Iconography**: Integrated **Remix Icon** library for modern, crisp navigation and UI icons (`ri-user-3-fill`, `ri-search-line`, etc.).
*   **Interactive Elements**: Added smooth CSS transitions and hover effects on buttons and navigation links.

### 3. Advanced Component Styling
*   **Button Centering**: Resolved an issue where button text was shifted upwards. We moved away from destructive percentage padding and implemented a **Flexbox Centering strategy** (`align-items: center`, `justify-content: center`).
*   **Box Layouts**: Created a split-hero section (`box1` and `box2`) using Flexbox for perfectly balanced content distribution.

### 4. Media Integration Troubleshooting
*   **Video Implementation**: Successfully integrated official Salesforce video content.
*   **YouTube Embed Logic**: Troubleshot why standard `<video>` tags don't work with YouTube URLs and implemented the correct `<iframe>` embed code with autoplay and muted parameters.
*   **Responsive Media**: Used `object-fit: cover` to ensure videos and images fill their containers without stretching.

## 🛠️ Built With
*   **HTML5**: Semantic structure.
*   **CSS3**: Custom variables, Flexbox layout, and modern animations.
*   **Remix Icons**: For premium vector iconography.

## 📂 Project Structure
*   `index.html`: The core structure and content.
*   `style.css`: The "Premium Design System" and layout logic.
*   `README.md`: Project documentation.

## 📖 How to Run
Simply open the `index.html` file in any modern web browser to view the interface.
