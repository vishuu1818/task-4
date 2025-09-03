 Install required libraries if you don’t have them
# !pip install requests beautifulsoup4 pandas

import requests
from bs4 import BeautifulSoup
import pandas as pd

# Base URL
base_url = "http://quotes.toscrape.com/page/{}/"

# Empty lists to store data
all_quotes = []
all_authors = []
all_tags = []

# Loop through multiple pages (1 to 10)
for page in range(1, 11):
    url = base_url.format(page)
    response = requests.get(url)

    # Parse page
    soup = BeautifulSoup(response.text, "html.parser")

    # Find all quote blocks
    quotes_div = soup.find_all("div", class_="quote")

    if not quotes_div:
        break  # stop if no more quotes

    for q in quotes_div:
        # Extract text
        quote_text = q.find("span", class_="text").text
        author = q.find("small", class_="author").text
        tags = [tag.text for tag in q.find_all("a", class_="tag")]

        # Append to lists
        all_quotes.append(quote_text)
        # Create DataFrame
df = pd.DataFrame({
    "Quote": all_quotes,
    "Author": all_authors,
    "Tags": all_tags })
        all_authors.append(author)
        all_tags.append(", ".join(tags))
# task-4
