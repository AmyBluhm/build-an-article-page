# Newspaper Article Layout Project

## Description
This project is a simple web page that simulates the layout of a newspaper article using HTML and CSS. It focuses on typography, spacing, and text styling to recreate the appearance of a traditional printed newspaper.

The design emphasizes readability and structure through the use of headings, paragraphs, and typographic hierarchy.

## Technologies Used
- HTML5
- CSS3

## Project Structure

### HTML Structure
The HTML document follows a standard structure with a `<head>` and `<body>` section.

The **head section** includes:
- Character encoding (`UTF-8`)
- Responsive viewport configuration
- A link to the external stylesheet (`styles.css`)
- The page title

The **body section** contains a `<main>` element with the class `newspaper`, which acts as the main container for the article content.

Inside this container, the following elements are included:

- Newspaper name (`.name`)
- Publication date (`.date`)
- Main headline (`.headline`)
- Sub-headline (`.sub-headline`)
- Author name (`.author`)
- Article paragraphs (`.text`)

## CSS Styling

### Base Configuration
The root `html` element defines a base font size of `24px`, which allows the use of relative units such as `rem` and `em`.

The `body` uses a light background color to contrast with the main article container.

### Newspaper Container
The `.newspaper` class styles the main content area:

- Fixed maximum width for readability
- Centered layout using automatic margins
- Internal spacing with padding
- White background
- Subtle shadow effect for visual separation

### Typography

- The `.name` uses a serif font and is centered to resemble a traditional newspaper title.
- Uppercase transformation is applied to `.name` and `.author`.
- The `.headline` is large, bold, and tightly spaced to attract attention.
- The `.sub-headline` uses italic styling and lighter weight to differentiate it from the main headline.
- The `.author` is bold to highlight authorship.
- The `.date` is centered and uses lighter font weight.

### Paragraph Styling
The `.text` class defines:

- Increased line height for readability
- Text indentation to mimic printed articles

Additionally, the `::first-letter` pseudo-element is used to:

- Enlarge and bold the first letter of each paragraph
- Create a stylistic effect similar to traditional newspaper design

## Purpose
The objective of this project is to practice:

- Structuring semantic content with HTML
- Applying typographic styles with CSS
- Using relative units such as `em` and `rem`
- Enhancing text presentation with pseudo-elements

## Possible Improvements
Future improvements may include:

- Adding multiple columns to better simulate newspaper layouts
- Incorporating images and captions
- Improving responsiveness for different screen sizes
- Using CSS Grid or Flexbox for advanced layout design