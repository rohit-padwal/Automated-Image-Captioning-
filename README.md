# Automated Image Captioning for News Media

## Overview
This project implements an automated image captioning tool that helps news agencies generate captions for images in their articles, improving workflow efficiency, accessibility, and SEO.

## Features
- Scrapes all images from a webpage URL.
- Generates captions using BLIP image captioning model.
- Saves captions to captions.txt.
- Handles relative URLs and skips unsupported image types.

## Installation
1. Clone the repository:
```
git clone <your-repo-url>
cd image_captioning_project
```
2. Install dependencies:
```
pip install -r requirements.txt
```

## Usage
1. Open automate_url_captioner.py and update the URL variable to your target webpage.
2. Run the script:
```
python automate_url_captioner.py
```
3. Check the generated captions.txt file for image URLs and captions.

## Notes
- Make sure to have a stable internet connection.
- For local images, you can modify the script to read images from a folder instead of scraping a URL.

## License
MIT License
