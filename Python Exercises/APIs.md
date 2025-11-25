# **APIs in Python**

APIs (Application Programming Interfaces) allow data analysts to **access, retrieve, and manipulate data** from external sources. They act as bridges between applications, enabling seamless communication between systems.


## **What is an API?**
An **API (Application Programming Interface)** defines how different software applications can communicate and interact with each other. It allows applications to request and exchange information in a structured way.

### **How APIs Work**
APIs work by:
1. A **client application** (your Python script) sends a request to an API **server**.
2. The server processes the request and sends back a **response**.
3. The response contains **data** (usually in JSON format) that can be used in your analysis.

### **Why Use APIs?**
- **Real-time data access** (weather, financial, social media, etc.)  
- **Automate data collection** for dashboards and reports  
- **Retrieve large datasets** without downloading files  
- **Enhance analysis** by integrating external data sources  

### **Common API Examples for Data Analysts**
- **Public APIs:** OpenWeather API (weather data), World Bank API (economic data)
- **Finance APIs:** Alpha Vantage API (stock market data), Yahoo Finance API
- **Social Media APIs:** Twitter API, Reddit API
- **Business APIs:** Google Maps API (location data), Salesforce API (CRM data)


## **Making API Requests in Python**
Python's `requests` library allows us to send API requests easily.

### **Installing the `requests` Library**
```bash
pip install requests
```

### **Making a Simple API Request (GET)**
Let's fetch **weather data** from Open-Meteo API:

```python
import requests

# API URL
url = "https://api.open-meteo.com/v1/forecast?latitude=40.71&longitude=-74.01&current_weather=true"

# Send GET request
response = requests.get(url)

# Check response status
if response.status_code == 200:
    print("Request successful!")
    print(response.json())  # Print API response as JSON
else:
    print("Request failed with status code:", response.status_code)
```


## **Understanding API Responses**
When making API requests, servers return **responses** with a **status code** indicating the outcome.

### **Common API Status Codes**
| **Status Code** | **Meaning** |
|---------------|------------|
| **200 OK** | Request was successful |
| **201 Created** | A new resource was created |
| **204 No Content** | Request was successful, but no data returned |
| **400 Bad Request** | The request was incorrect (e.g., missing parameters) |
| **401 Unauthorized** | API key or authentication required |
| **403 Forbidden** | The request is not allowed |
| **404 Not Found** | Requested resource does not exist |
| **500 Internal Server Error** | The API server encountered an error |

---

## **Handling JSON Data in Python**
Most APIs return **JSON (JavaScript Object Notation)**, a structured format similar to Python dictionaries.

### **Parsing JSON API Responses**
```python
# Convert JSON response to a Python dictionary
data = response.json()

# Extract specific information
temperature = data["current_weather"]["temperature"]
print(f"Current temperature: {temperature}°C")
```


## **API Authentication**
Some APIs require authentication using **API keys, OAuth, or tokens**.

### **API Key Authentication**
Many APIs require an **API key** for access:
```python
api_key = "your_api_key_here"
url = f"https://api.example.com/data?api_key={api_key}"

response = requests.get(url)
print(response.json())
```

### **Using Headers for Authentication**
Some APIs require authentication in **headers**:
```python
headers = {"Authorization": "Bearer your_api_key_here"}
response = requests.get("https://api.example.com/data", headers=headers)
print(response.json())
```


## **Using API Query Parameters**
Some APIs allow filtering and refining results using **query parameters**.

### **Example: Fetching News with Parameters**
```python
API_KEY = "your_api_key"
url = f"https://newsapi.org/v2/top-headlines?country=us&category=business&apiKey={API_KEY}"

response = requests.get(url)
print(response.json())
```

### **Example: Fetching Economic Data**
```python
url = "https://api-server.dataquest.io/economic_data/countries?filter_by=region=Sub-Saharan%20Africa"
response = requests.get(url)

print(response.json())
```


## **Handling API Errors and Exceptions**
APIs can return errors due to **invalid requests**, **expired API keys**, or **server issues**.

### **Handling Errors Gracefully**
```python
try:
    response = requests.get(url)
    response.raise_for_status()  # Raises an error for bad responses (4xx, 5xx)
    data = response.json()
    print("Data retrieved successfully!")
except requests.exceptions.HTTPError as err:
    print("HTTP error occurred:", err)
except requests.exceptions.ConnectionError:
    print("Network error! Check your internet connection.")
except requests.exceptions.Timeout:
    print("Request timed out. Try again later.")
except Exception as err:
    print("An error occurred:", err)
```



## **Real-World API Use Cases for Data Analysts**
### **Fetching Financial Data (Alpha Vantage API)**
```python
url = "https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=5min&apikey=your_api_key"
response = requests.get(url)
print(response.json())
```

### **Fetching Twitter Data (Twitter API)**
```python
headers = {"Authorization": "Bearer your_twitter_api_key"}
url = "https://api.twitter.com/2/tweets/search/recent?query=python"

response = requests.get(url, headers=headers)
print(response.json())
```

### **Loading API Data into Pandas**
```python
import pandas as pd

url = "https://api.exchangerate-api.com/v4/latest/USD"
response = requests.get(url)

if response.status_code == 200:
    data = response.json()
    exchange_rates = pd.DataFrame(data["rates"].items(), columns=["Currency", "Exchange Rate"])
    print(exchange_rates.head())  # Display first 5 rows
```

---

## **API Rate Limits & Best Practices**
APIs often have **rate limits** (restrictions on how often you can make requests).

### **10.1 Avoiding API Limits**
- **Read API documentation** – Know the limits  
- **Use caching** – Store previous responses instead of making repeated requests  
- **Respect rate limits** – Wait between requests (`time.sleep()`)  
- **Paginate results** – Some APIs return data in pages  

```python
import time

for i in range(5):  # Example loop for multiple requests
    response = requests.get(url)
    print(response.json())
    time.sleep(1)  # Wait 1 second between requests
```

## **TL;DR**
- **APIs allow data analysts to access external data for analysis and automation**  
- **Use Python's `requests` library** to interact with APIs  
- **Understand authentication methods** (API keys, headers, OAuth)  
- **Work with JSON responses** and extract useful information  
- **Use query parameters to filter data efficiently**  
- **Handle errors properly to prevent script failures**  
- **Apply APIs in real-world use cases** for finance, weather, and automation  

