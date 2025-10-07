# School Fee Invoice Generator

This is a comprehensive, client-side web application for generating professional school fee invoices. It is designed with a user-friendly interface that provides a live preview of the invoice as you enter the details. The project is built using plain HTML, Tailwind CSS, and JavaScript, with no backend required.

## Features

*   **Live Invoice Preview**: See your changes in real-time as you fill out the invoice details.
*   **High Customization**:
    *   Modify all institution and student details.
    *   Upload your own institution logo.
    *   Select from a wide range of currencies and country flags to display in the header.
*   **Random Data Generation**: Instantly populate the form with sample data for quick testing and demonstration purposes.
*   **Bulk Invoice Generation**:
    *   Automatically generate multiple invoices for a specified number of students.
    *   Each invoice is created with unique, randomized data.
    *   Download all generated invoices (PDF and PNG formats) along with a `student_data.txt` file in a single ZIP archive.
*   **Multiple Download Options**:
    *   Download the invoice as a high-quality **PDF**.
    *   Download the invoice as a **PNG** image.
    *   Download a **ZIP** package containing both the PDF and PNG versions.
*   **Responsive Design**: The layout is optimized for both desktop and mobile devices.
*   **Zero Backend**: The entire application runs in the browser, making it easy to deploy and use offline.

## Technologies Used

*   **HTML5**: For the structure of the application.
*   **Tailwind CSS**: For modern and responsive styling, loaded via CDN.
*   **JavaScript (ES6+)**: For all the application logic, including data handling, updates, and file generation.
*   **Libraries**:
    *   **html2canvas**: To capture the rendered HTML invoice as a canvas element, which is then used to create images and PDFs.
    *   **jsPDF**: To convert the captured canvas into a PDF document.
    *   **JSZip**: To create ZIP archives for bulk downloads.
    *   **FileSaver.js**: To trigger the file download dialog in the browser.

## Getting Started

No complex setup is required. You can run this application directly in your web browser.

### Prerequisites

You only need a modern web browser that supports HTML5, CSS3, and JavaScript.

### Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd your-repository-name
    ```
3.  **Open the `index.html` file:**
    You can open `index.html` directly in your browser. However, for the best experience and to avoid potential browser security restrictions (CORS) related to loading local files, it is recommended to serve the file from a local web server.

    A simple way to do this is using Python's built-in HTTP server:
    ```bash
    # For Python 3
    python -m http.server

    # For Python 2
    python -m SimpleHTTPServer
    ```
    Then, open your browser and go to `http://localhost:8000`.

## File Structure

```
.
├── Collage Logo/
│   └── Logo.png      # Default institution logo
├── flags/
│   ├── brazil.svg
│   ├── cambodia.svg
│   └── ...           # SVG files for all country flags
└── index.html        # The single file containing all HTML, CSS, and JS
```

## How It Works

The application is contained within a single `index.html` file.

*   **UI**: The user interface is split into two main panels. The right panel contains a form for data input, while the left panel shows a live preview of the invoice.
*   **Data Binding**: JavaScript event listeners on the form fields capture user input and immediately update the corresponding elements in the invoice preview.
*   **File Generation**: When a user clicks a download button:
    1.  `html2canvas` is used to take a "screenshot" of the invoice preview panel and convert it into a `<canvas>` element.
    2.  For **PNG** downloads, the canvas data is converted to a data URL and attached to a link that is programmatically clicked.
    3.  For **PDF** downloads, the canvas data is converted to a JPEG image, which is then embedded into a new PDF document created by `jsPDF`.
    4.  For **ZIP** downloads, both the PNG and PDF are generated as blobs and added to a new ZIP archive using `JSZip`, which is then downloaded.
*   **Bulk Generation**: The bulk generation feature loops a specified number of times, creating randomized data and capturing each resulting invoice as a canvas. These are then compiled into a ZIP archive.