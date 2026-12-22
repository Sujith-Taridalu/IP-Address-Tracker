# IP-Address-Tracker

This project is a simple yet effective tool that allows users to determine the physical location associated with any IP address. By entering an IP address, the tool leverages geolocation APIs to fetch and display information such as the country, city, latitude, and longitude of the IP address in question.

This tool can be useful for cybersecurity professionals, network administrators, or anyone interested in understanding the geographical distribution of IP traffic.

**Key Features:**

Easy-to-use interface for entering and searching IP addresses.

Accurate geolocation results.

Display of essential geographical details including city, country, and coordinates.

Lightweight and quick to deploy.


## Setup

1. Get a free API key from [ipgeolocation.io](https://ipgeolocation.io).
2. Install the dependency: `pip install requests` (Tkinter ships with most Python installs).
3. Set the key as an environment variable and run the app:

```bash
export IPGEOLOCATION_API_KEY="your_key_here"
python project.py
```

The key is read from the environment and is never stored in the code.

This project is hosted on GitHub and is open for contributions, improvements, or suggestions. Feel free to explore, use, and enhance it!
