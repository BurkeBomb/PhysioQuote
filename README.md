# Physiotherapy Quote Builder

A React-based application for generating physiotherapy quotes with treatment codes, patient details, PDF export, and quote history.

## 🚀 Features

- Add patient and treatment details
- Auto-calculate totals
- Export quotes as PDF
- Save and view quote history
- Search/filter saved quotes

## 🛠️ Tech Stack

- React + Vite
- html2pdf.js
- LocalStorage
- PostCSS + Autoprefixer

## 📦 Setup

1. Clone the repository or unzip the project
2. Navigate to the project folder
3. Run `npm install` to install dependencies
4. Run `npm run dev` to start the development server
5. Visit `http://localhost:5173` in your browser

## 🌐 Deployment

To deploy on Vercel:

1. Push the project to GitHub
2. Go to https://vercel.com and import the repository
3. Vercel auto-detects Vite + React
4. Click Deploy

## 📁 Folder Structure

physio-quote-builder/
├── index.html
├── package.json
├── postcss.config.js
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── components/
    │   └── PhysiotherapyQuoteBuilder.jsx
    └── styles/
        └── QuoteBuilder.css
# PhysioQuote
