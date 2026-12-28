# 🔎 WikiSearch

A simple and responsive web application to search Wikipedia articles using keywords and explore relevant information.


## 🛠️ Technologies & Tools

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## ✨ Features

- 🔍 Search for Wikipedia articles using keywords.
- ⚡ Fetch and display search results dynamically without reloading the page.
- 📄 Display article titles, URLs, and descriptions.
- ⏳ Show a loading spinner while fetching search results.
- 🔗 Open articles directly on Wikipedia in a new tab.

## 🖥️ Preview

![WikiSearch Preview](screenshots/wiki-search-preview.png)

## 🚀 Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Structure of the application |
| **CSS3** | Styling and layout |
| **Bootstrap** | Responsive design and utility classes |
| **JavaScript** | Application functionality |
| **JavaScript Fetch API** | Fetching search results from the API |
| **Git** | Version control |
| **GitHub** | Source code hosting |
| **Vercel** | Application deployment |

## 🌐 API Used

This project uses the CCBP Wiki Search API to retrieve Wikipedia search results.

- **API Endpoint:** `https://apis.ccbp.in/wiki-search?search=`

The API returns search results containing article titles, links, and descriptions.

## 📂 Project Structure

```text
wiki-search-app/
├── index.html
├── README.md
├── css/
│   └── style.css
└── js/
    └── script.js
```


## ⚙️ How to Run the Project Locally

1. Clone this repository:

   ```bash
   git clone https://github.com/akshay-appala/wiki-search-app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd wiki-search-app
   ```

3. Open the project in Visual Studio Code.
4. Open `index.html` in your browser, or use the **Live Server** extension in VS Code.
5. Enter a keyword in the search box and press **Enter** to explore the results.


## 🌍 Deployment

This application is deployed using **Vercel**.

- 👉 **Live Application:** [Visit WikiSearch](https://wiki-search-app-xi.vercel.app/)