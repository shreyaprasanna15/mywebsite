# Personal Portfolio Website

This is my personal portfolio website showcasing my bio-data, resume, and a small interactive homepage.  
The site is designed using **HTML**, **CSS**, **JavaScript**, and **jQuery**.

---

## 🌟 Features

### ** Home Page**
- Displays a profile picture and welcome message  
- Includes a button to dynamically change the background color  
- Simple and clean layout  

### ** Resume Page**
- Shows my educational background  
- Lists my technical skills  
- Neatly structured using semantic HTML tags  

### ** Bio-data Page**
- Loads personal details from a JSON file  
- Uses jQuery's `$.getJSON()` to fetch and display data  
- Cleanly formatted in a table layout  

---

## 📂 Project Structure

mywebsite/
│
├── index.html
├── resume.html
├── biodata.html
│
├── css/
│ └── style.css
│
├── js/
│ ├── jquery-3.6.0.min.js
│ └── script.js
│
├── data/
│ └── biodata.json
│
└── images/
└── profile.jpg


---

##  Technologies Used

- **HTML5**
- **CSS3**
- **JavaScript**
- **jQuery**
- **JSON**

---

##  How to Run the Project

### Option 1: Open Directly  
Just double-click `index.html` to open it in your browser.  
(Bio-data page requires a server for JSON loading.)

### Option 2: Using XAMPP  
1. Copy the project folder into:
C://xampp/htdocs/
2. Start Apache in XAMPP  
3. Open:
http://localhost/mywebsite/

---

## 📌 Notes

- The `biodata.json` file must be loaded through a server  
(JSON cannot load from a direct `file:///` URL)
- jQuery file must be included before your script file
- Works perfectly on XAMPP / Apache / any static server

---

##  Author

**Shreya Prasanna Kumar**

A simple portfolio project built with love, learning, and creativity 
