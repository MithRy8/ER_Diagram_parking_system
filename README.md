
#  Comic-Con India: Multi-Zone Parking System

This project features a streamlined ER diagram designed for high-traffic events like Comic-Con. The system manages everything from VIP cosplayer parking to EV charging stations across multiple levels and zones.

###  Key Highlights

* **Smart Allocation:** The system automatically matches vehicle types (Bikes, SUVs, EVs) to suitable parking spots.
* **Special Access Tracking:** Built-in support for reserved categories like **Exhibitors, VIPs, Staff, and Cosplayers** with heavy props.
* **Seamless Sessions:** By separating "Sessions" from "Vehicles," the system easily handles a car visiting the venue multiple times across a 3-day event.
* **Real-time Availability:** Designed to track exactly which spots are occupied and which zones are full at any given second.

###  Core Architecture

1.  **The Venue:**  `parking_zones`: Defines the physical layout (Levels/Zones).
    * `parking_spots`: Individual slots with specific rules (e.g., "EV Only" or "Reserved for VIP").
2.  **The Movement:**  `vehicles`: Stores the basic info of any car or bike entering the facility.
    * `parking_sessions`: The heart of the DB—tracks exactly when a vehicle enters and leaves a specific spot.
3.  **The Transaction:**  `tickets`: The digital or physical pass issued at entry.
    * `payments`: Tracks the calculation of fees and payment status upon exit.

