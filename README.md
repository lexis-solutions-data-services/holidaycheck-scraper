# Holidaycheck Hotel Scraper

![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/holidaycheck.png)

This Apify actor scrapes hotel information from [Holidaycheck.de](https://www.holidaycheck.de), a popular travel website in Germany. The actor can extract detailed hotel data including title, price, rating, location, score, review count, primary image, and image URLs. It can handle pagination to gather data from multiple pages and outputs the data in JSON format.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/AoOOTobj36yeWrUvk/hOUFcAjaEDmjs2erW-unnamed_%281%29.jpeg" alt="Holidaycheck.de Hotels Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/holidaycheck-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Table of Contents

- [Holidaycheck Hotel Scraper](#holidaycheck-hotel-scraper)
  - [Table of Contents](#table-of-contents)
  - [Features](#features)
  - [Input](#input)
  - [Output](#output)
  - [Usage](#usage)
  - [Need to scrape other business data?](#need-to-scrape-other-business-data)
  - [Limitations](#limitations)


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.1.5` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `holidaycheck-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Features

- Scrapes detailed hotel information including title, price, rating, location, score, reviewCount, primaryImage and imgUrls.
- Handles pagination to gather data from multiple pages.
- Outputs data in JSON format for easy integration with other tools.

## Input

The actor accepts the following input parameters in JSON format:

- `startUrls` (array): List of URLs to start the scraping process from. It can be a search or detail hotel url.

  ```json
  {
    "startUrls": [
      {
        "url": "https://www.holidaycheck.de/dh/hotels-spanien/29ed38c7-75eb-362c-923e-4bab92dd0b22?availability=1&deal=1&p=4&travelkind=package"
      },
      {
        "url": "https://www.holidaycheck.de/hi/viva-blue-spa/fd00ef3a-7010-3606-9909-9c7d0f395342"
      }
    ]
  }
  ```

- `maxItems` (integer): Maximum number of items to scrape.

- `proxyConfiguration` (object): Proxy settings for the scraping process.

## Output

The actor produces output in JSON format with the following structure:

```json
{
  "title": "Iberostar Selection Fuerteventura Palace",
  "price": 2.127,
  "location": "Pasaje Playa, 1 35626 Morro Jable Fuerteventura Spanien",
  "score": 5.6,
  "reviewCount": 5.008,
  "primaryImage": "https://media-cdn.holidaycheck.com/w_768,h_432,c_fill,q_auto,f_auto/ugc/images/e7b92680-ffa7-48ce-89f5-60bbe5cf87f0",
  "imgUrls": [
    "https://media-cdn.holidaycheck.com/w_768,h_432,c_fill,q_auto,f_auto/ugc/images/08565038-0926-41a8-8f01-8a72999103a4"
  ]
}
```

## Usage

1. Create a new task: In the Apify console, create a new task for the Holidaycheck Hotel Scraper actor.

2. Configure input: Provide the necessary input parameters as described above.

3. Run the task: Start the task to begin scraping data.

4. Retrieve output: Once the task is complete, download the output in JSON format.

## Need to scrape other business data?

👉 Scrape HRS Reviews with [Hrs Reviews Scraper](https://apify.com/lexis-solutions/hrs-reviews-scraper)

## Limitations

- The scraper is subject to the limitations and restrictions of Holidaycheck.de, including potential rate limits and CAPTCHAs.
- The actor's performance may vary based on the website's response times and structure changes.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us on our [website](https://www.lexis.solutions/?ref=apify-profile), [Email](mailto:scraping@lexis.solutions), or [LinkedIn](https://www.linkedin.com/company/lexis-solutions).
