# Understanding How You Connect: DHCP and DNS

Connecting to a network involves two background "translators" that work together to get you online. One gives your device an identity, while the other helps you navigate the web.

## Learning goals

*   Identify the role of DHCP in assigning unique IP addresses to devices on a network.
*   Explain how DNS translates human-friendly domain names into numerical IP addresses.

## Key ideas

**DHCP (Dynamic Host Configuration Protocol)** acts as the network's host. When you join a network, DHCP automatically assigns your device a temporary "home address" called an **IP address** (a unique numerical label like `192.168.1.15`). Without this unique label, your device would clash with others, and data wouldn't know where to go.

**DNS (Domain Name System)** serves as the internet's phonebook. Computers communicate using numbers, but humans prefer names like `google.com`. DNS acts as a directory that looks up the specific IP address associated with the name you type into your browser.

These two systems allow you to join a network and start browsing without having to manually configure complex settings or memorize long strings of numbers.

## Worked example

Imagine you walk into a busy coffee shop to get some work done on your laptop.

1.  **The DHCP Step:** You don't have a reserved seat, so you ask the host (the **DHCP Server**) where you can sit. The host checks their seating chart and says, "Table 12 is free; you can have it for two hours."
    *   **Table 12** is your temporary **IP address**.
    *   The **two-hour limit** is your **Lease Time**, as DHCP addresses are temporary.

2.  **The DNS Step:** Once seated, you want to order a "Caramel Macchiato." You don't know the item's SKU number or the GPS coordinates of the espresso machine; you just know the name. You look at the menu (the **DNS Server**) to find what that name corresponds to in the shop's system.
    *   **"google.com"** is the name on the menu.
    *   **142.250.190.46** is the actual number the network needs to fetch the data for you.

## Knowledge check

**Scenario:** You open your phone at a local cafe and successfully connect to the WiFi. You then type `weather.com` into your browser.

1.  Which service provided your phone with its own unique IP address so it could communicate with the router?
    *   **Answer:** DHCP.
    *   **Reason:** DHCP is responsible for assigning a unique identity (IP address) to new devices joining a network.

2.  When you typed `weather.com`, your phone needed to find the numerical address for that website. Which system handled this translation?
    *   **Answer:** DNS.
    *   **Reason:** DNS acts as a directory or "phonebook" that translates human-readable names into the numerical IP addresses that computers use.

## Sources

*   [RFC 2131 - Dynamic Host Configuration Protocol](https://datatracker.ietf.org/doc/html/rfc2131)
*   [RFC 1034 - Domain Names: Concepts and Facilities](https://datatracker.ietf.org/doc/html/rfc1034)