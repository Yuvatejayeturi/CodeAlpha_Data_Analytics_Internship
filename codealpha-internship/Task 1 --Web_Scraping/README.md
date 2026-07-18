# CodeAlpha - Task 1: Web Scraping

## 📌 Project Overview

This project demonstrates Web Scraping using Python. The objective is to extract book information from a public website and store the collected data in a structured format for further analysis.

---

## 🎯 Objective

To collect data from a website using Python web scraping libraries and create a clean dataset that can be used for data analysis and visualization.

---

## 🛠️ Technologies Used

- Python
- Requests
- BeautifulSoup (bs4)
- Pandas

---

## 📂 Dataset

The dataset was created by scraping book information from a public website.

### Extracted Fields

- Book Title
- Price
- Rating

The scraped data was saved as:

`books.csv`

---

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Send a request to the target website.
3. Parse the HTML content using BeautifulSoup.
4. Extract book details such as:
   - Title
   - Price
   - Rating
5. Store the extracted data in a Pandas DataFrame.
6. Export the dataset to a CSV file (`books.csv`).

---

## 📊 Sample Output

| Title | Price | Rating |
|-------|--------|--------|
| Book 1 | £51.77 | Three |
| Book 2 | £53.74 | One |
| Book 3 | £24.99 | Five |

---

## 📁 Project Structure

```
Task1_WebScraping/
│
├── web_scraping.ipynb
├── books.csv
└── README.md
```

---

## ✅ Results

- Successfully scraped book information from the website.
- Extracted and cleaned the required data.
- Saved the data into a CSV file for further analysis.

---

## 📚 Learning Outcomes

- Understanding HTML page structure.
- Using Requests to access web pages.
- Parsing HTML using BeautifulSoup.
- Extracting structured data.
- Creating datasets with Pandas.

---

## 👨‍💻 Author

**Yuva Teja**

B.Tech – Computer Science & Engineering (Cyber Security)

CodeAlpha Data Analytics Internship