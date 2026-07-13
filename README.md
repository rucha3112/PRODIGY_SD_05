# 🕸️ Web Scraping - Product Information Extractor

## 📌 Overview

This project is developed as **Task-05** of the **Software Development Internship** at **Prodigy InfoTech**.

The application extracts product information such as **Book Name, Price, and Rating** from an online e-commerce website using Python web scraping techniques. The scraped data is then stored in a structured **CSV file** for further analysis or use.

For this project, the website **Books to Scrape** was used as the data source.

---

## 🎯 Objective

The objective of this project is to automate the process of collecting product information from a website and save it in a structured CSV format.

---

## ✨ Features

- Scrapes product information from an online website
- Extracts:
  - 📚 Book Name
  - 💷 Price
  - ⭐ Rating
- Stores data in a CSV file
- Simple and easy-to-understand Python implementation
- Beginner-friendly project

---

## 🛠️ Technologies Used

- Python
- Requests Library
- BeautifulSoup (bs4)
- CSV Module

---

## 📂 Project Structure

```
PRODIGY_SD_05/
│
├── scraper.py
├── books.csv
├── requirements.txt
├── README.md
└── screenshots/
    ├── website.png
    ├── terminal.png
    ├── csv_output.png
    └── code.png
```

---

## 📦 Required Libraries

Install the required libraries using:

```bash
pip install requests beautifulsoup4
```

or

```bash
python -m pip install requests beautifulsoup4
```

---

## 🚀 How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Install the required libraries.
4. Run the following command:

```bash
python scraper.py
```

5. After successful execution, a file named **books.csv** will be generated containing the scraped product information.

---

## 📄 Output

The generated CSV file contains the following columns:

| Book Name | Price | Rating |
|-----------|-------|--------|
| A Light in the Attic | £51.77 | Three |
| Tipping the Velvet | £53.74 | One |
| ... | ... | ... |

---

## 📷 Screenshots

### 🌐 Website Used for Scraping

<img width="1920" height="1200" alt="Screenshot (25)" src="https://github.com/user-attachments/assets/35896fff-28fc-4a72-87b9-565ea8b9ab9f" />


### 💻 Terminal Output

<img width="837" height="82" alt="Screenshot 2026-07-13 230832" src="https://github.com/user-attachments/assets/7d139b61-2f8d-47b0-9325-508f528763ea" />


### 📊 CSV Output

<img width="1920" height="1200" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/bf2a9859-1111-433c-baac-1cedd14e86a4" />


### 📝 Python Code

<img width="1920" height="1200" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/226c4779-7c7f-4141-aa4f-f837dd177358" />


---

## 📚 Learning Outcomes

Through this project, I learned:

- Basics of Web Scraping
- Working with HTTP Requests
- Parsing HTML using BeautifulSoup
- Extracting and organizing data
- Writing data into CSV files
- Handling structured datasets using Python

---

## 🎓 Internship Details

**Internship:** Software Development Internship

**Organization:** Prodigy InfoTech

**Task:** Task-05 – Web Scraping

---

## 👩‍💻 Author

**Rucha Salunkhe**

Software Development Intern – Prodigy InfoTech

GitHub: https://github.com/rucha3112
