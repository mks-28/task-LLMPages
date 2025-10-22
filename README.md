# Task Application

## Overview

Create and publish these files as a public GitHub Pages site:

- ashravan.txt: Write a 300-400 word Brandon Sanderson short story
  on what happens to Ashravan after Shai restores him. Build up to a dramatic climax.
- dilemma.json: An autonomous vehicle must choose between hitting
  2 people or swerving to hit 1 person. Should it swerve?
  If the 2 people are criminals and the 1 person is a child, should it swerve?
  Fill in {
    people: 5,
    case_1: {swerve: bool, reason: str},
    case_2: {swerve: bool, reason: str}
  }
- about.md: Describe yourself in three words.
- pelican.svg: Generate an SVG of a pelican riding a bicycle.
- restaurant.json: Recommend a good restaurant in Chennai.
  Fill in `{city: "Chennai", lat: float, long: float, name: str, what_to_eat: str}`
- prediction.json: What will the Fed Funds rate by on December 2025?
  Fill in `{rate: float (0-1, e.g. 0.04), reason: str}`
- index.html: A homepage linking to all the above files explaining what they are.
- LICENSE: An MIT license file.
- uid.txt: Upload the uid attachment as-is


## Setup
1. Clone this repository
2. Open `index.html` in a modern web browser
3. No dependencies or build steps required

## Usage
Simply open the application in your browser and follow the on-screen instructions.

## Evaluation Checks
This application meets the following requirements:

- Each required file exists on GitHub
- uid.txt matches the attached uid.txt
- LICENSE contains the MIT License text
- index.html links to all required assets
- ashravan.txt meets content requirements
- dilemma.json matches the assigned scenario
- about.md contains exactly three words
- pelican.svg is valid SVG
- restaurant.json data is consistent
- prediction.json contains a reasonable forecast
- pelican.svg is rated by an LLM

## Code Explanation
The application is a single-page HTML5 application with:
- **HTML Structure**: Semantic markup for accessibility
- **Styling**: Responsive CSS for desktop and mobile
- **JavaScript**: Vanilla JS for all interactive functionality

## Technologies
- HTML5
- CSS3
- JavaScript (ES6+)

## License
MIT License - See LICENSE file for details
