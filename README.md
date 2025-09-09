# 📌 Barcode Scanner & Generator App

## 📖 Overview

This **Next.js application** seamlessly integrates two core functionalities on a single page:

1. **Barcode Scanner**  
  Utilizes the device’s camera (powered by [`html5-qrcode`](https://github.com/mebjas/html5-qrcode)) for real-time barcode and QR code scanning.
  - Automatically detects available cameras and enables easy switching.
  - Supports dynamic opening and closing of the scanner.
  - Fully responsive across desktop and mobile platforms.

2. **Barcode Generator**  
  Generates secure, random **8-digit alphanumeric codes** and renders them as barcodes using [`react-barcode`](https://github.com/kciter/react-barcode).
  - Allows users to download each barcode as a PNG image via [`html2canvas`](https://github.com/niklasvh/html2canvas).
  - Features a modern, intuitive UI styled with TailwindCSS.

---

## ⚡ Tech Stack

- **Next.js 13+** with client-side components
- **React Hooks** (`useState`, `useEffect`, `useRef`)
- **TailwindCSS** for responsive design
- **Key Libraries**:
  - `html5-qrcode` — Camera access and barcode scanning
  - `react-barcode` — Barcode rendering
  - `html2canvas` — Export barcodes as PNG images

---

## 🖥️ Features

- **Camera-based Scanner**: Select front or rear camera, start/stop scanning.
- **Random Code Generator**: Secure generation of 8-digit alphanumeric codes.
- **Barcode Download**: Save generated barcodes as PNG files.
- **Responsive Layout**:
  - **Desktop**: Scanner and Generator displayed side by side.
  - **Mobile**: Components stack vertically for optimal usability.
- **Minimal UI**: Clean design with cards, spacing, and subtle shadows.

---

## 🚀 Getting Started

1. Open the application in your browser.
2. Use the **Scanner** to scan barcodes or QR codes with your camera.
3. Access the **Generator** to create and download random barcodes.
4. Enjoy a seamless experience on both mobile and desktop devices.

---
