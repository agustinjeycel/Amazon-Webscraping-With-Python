# Amazon Product Web Scraping using Python

## Project Overview

This project demonstrates how to collect product information from Amazon using Python web scraping techniques. The scraper sends an HTTP request to an Amazon product page, parses the HTML source code using BeautifulSoup, and extracts product details such as the title, price, rating, and review count.

The collected data can be exported to CSV or stored in a database for further analysis and visualization.

> **Note:** Amazon employs anti-bot protection mechanisms such as CAPTCHA and request filtering. As a result, some requests may return a verification page instead of the actual product page. This project is intended for educational purposes to demonstrate web scraping concepts and HTML parsing.

---

## Objectives

* Understand the fundamentals of web scraping using Python.
* Learn how to send HTTP requests to web pages.
* Parse HTML documents using BeautifulSoup.
* Extract product information from an e-commerce website.
* Export scraped data for analysis.
* Develop a foundation for automated data collection projects.

---

## Dataset

**Source:** Amazon Product Pages

**Sample Data Collected**

* Product Title
* Product Price
* Product Rating
* Number of Customer Reviews
* Product URL

---

## Tools & Libraries

* Python
* Requests
* BeautifulSoup (bs4)
* Pandas
* Jupyter Notebook

---

## Project Workflow

1. Import the required Python libraries.
2. Specify the Amazon product URL.
3. Send an HTTP request with request headers.
4. Parse the webpage using BeautifulSoup.
5. Locate HTML elements containing product information.
6. Extract the desired data.
7. Store the results in a Pandas DataFrame.
8. Export the data to a CSV file.

---

## Features

* Retrieves Amazon product pages
* Parses HTML content
* Extracts product title
* Extracts product price
* Extracts product ratings
* Extracts review count
* Stores scraped information in a structured format
* Exports results to CSV

---

## Challenges Encountered

During development, several challenges were encountered:

* Amazon returned CAPTCHA pages instead of product pages.
* Product elements were unavailable because the HTML content differed from the browser version.
* Some product information was dynamically rendered or protected by anti-bot measures.
* Different products may use different HTML structures for displaying prices.

These challenges highlighted the importance of inspecting webpage elements and understanding website protection mechanisms.

---

## Skills Demonstrated

* Python Programming
* Web Scraping
* HTML Inspection
* HTTP Requests
* BeautifulSoup
* Data Extraction
* Data Cleaning
* Pandas
* CSV Export
* Problem Solving
* Debugging

---

## Future Improvements

* Scrape multiple products automatically.
* Store data in a MySQL database.
* Schedule automatic daily price tracking.
* Create price trend visualizations using Matplotlib or Power BI.
* Build a dashboard to monitor historical price changes.
* Implement browser automation with Selenium to handle JavaScript-rendered content.

---

## Conclusion

This project demonstrates the fundamentals of web scraping and automated data collection using Python. It provided hands-on experience with sending HTTP requests, parsing HTML documents, identifying webpage elements, and extracting structured information from an e-commerce website. It also introduced common real-world challenges such as anti-bot protection and dynamic webpage content, reinforcing the importance of debugging and adapting scraping techniques.

Although Amazon limits automated access to its pages, this project strengthened practical skills in Python programming, data extraction, and web technologies that are applicable to a wide range of data analytics and data engineering tasks.
