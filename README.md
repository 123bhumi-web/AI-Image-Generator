# AI Image Generator

## Overview

AI Image Generator is a web-based application that allows users to create images from text descriptions. It uses the Hugging Face Inference API to convert user-provided prompts into AI-generated images.

The application is built using HTML, CSS, and JavaScript, with a simple interface that makes image generation easy and accessible.

## Features

- **Text-to-Image Generation:** Converts text prompts into AI-generated images.
- **Hugging Face Integration:** Uses the Hugging Face Inference API for image generation.
- **Loading Indicator:** Displays a loading animation while an image is being generated.
- **Image Preview:** Shows the generated image directly in the application.
- **Download Option:** Allows users to download the generated image.
- **Simple Interface:** Provides an easy-to-use interface for entering prompts and generating images.

## Technology Stack

| Category | Technologies |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Functionality | JavaScript |
| AI Integration | Hugging Face Inference API |
| AI Model | ZB-Tech/Text-to-Image |

## Project Structure

```text
AI-Image-Generator/
│
├── AI Image Generator/
│   ├── images/
│   │   ├── bg.jpg
│   │   ├── download.svg
│   │   ├── img-1.jpg
│   │   └── loader.svg
│   │
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   └── README.md
│
└── README.md
```

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- A modern web browser
- Visual Studio Code
- Hugging Face API access

### 1. Clone the Repository

```bash
git clone https://github.com/123bhumi-web/AI-Image-Generator.git
```

### 2. Navigate to the Project Folder

```bash
cd AI-Image-Generator
cd "AI Image Generator"
```

### 3. Configure API Access

The application uses the Hugging Face Inference API to generate images.

Obtain an API access token from Hugging Face and configure it locally in the `KEY` constant in `script.js`.

Keep your token private and never commit it to a public repository.

### 4. Run the Application

Open the `index.html` file in your browser, or use the Live Server extension in Visual Studio Code.

## How It Works

1. Enter a text description in the prompt field.
2. Click the Generate button.
3. The application sends the prompt to the Hugging Face Inference API.
4. The generated image is displayed in the image gallery.
5. Use the download option to save the generated image.

## Future Enhancements

- Add support for multiple image generation.
- Provide additional image customization options.
- Improve image generation and loading experience.
- Enhance the user interface and responsiveness.
- Improve API key security through backend integration.
