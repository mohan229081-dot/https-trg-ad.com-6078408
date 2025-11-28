import requests

url = "https://trg-ad.com/6078408"

try:
    response = requests.get(url, allow_redirects=True) # allow_redirects=True is default
    print("Final URL:", response.url)
    print("Status Code:", response.status_code)
    # Now you can work with the content from the final URL
    # print(response.text)

except requests.exceptions.RequestException as e:
    print("An error occurred:", e)
