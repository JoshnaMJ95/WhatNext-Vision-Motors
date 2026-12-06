# 🚗 WhatNext Vision Motors
### Salesforce-Based Vehicle Management System

A Salesforce-powered vehicle management solution designed to streamline vehicle inventory, customer management, dealer allocation, vehicle orders, test drives, and service requests.

## 📌 Project Overview

**WhatNext Vision Motors** is a Salesforce application developed to simplify and organize vehicle dealership operations. It provides a centralized platform to manage vehicle stock, customer details, dealer information, orders, test drives, and service requests.

The system uses Salesforce declarative automation and Apex programming to improve operational efficiency and maintain accurate inventory records.

## ✨ Key Features

- **Vehicle Management:** Maintain vehicle models, pricing, availability, and stock quantities.
- **Customer Management:** Store and manage customer contact details and vehicle preferences.
- **Dealer Management:** Maintain dealer information and support dealer assignment.
- **Vehicle Order Management:** Create and manage vehicle orders.
- **Stock Validation:** Prevent orders when the requested vehicle is out of stock and display an appropriate error.
- **Automatic Dealer Assignment:** Use Salesforce Flow to automate dealer allocation.
- **Test Drive Management:** Manage test-drive bookings and automate reminder notifications.
- **Service Request Management:** Track customer vehicle service requests.

## 🛠️ Technologies Used

- Salesforce CRM
- Apex Programming
- Apex Triggers
- Batch Apex
- Scheduled Apex
- Salesforce Flows
- Custom Objects and Fields
- Salesforce Lightning Platform

## 🏗️ Salesforce Components

### Custom Objects

1. Vehicle
2. Vehicle Dealer
3. Vehicle Customer
4. Vehicle Order
5. Vehicle Test Drive
6. Vehicle Service Request

### Apex Components

- `VehicleOrderTrigger` – Handles vehicle order-related trigger events.
- `VehicleOrderTriggerHandler` – Contains the order trigger handling logic.
- `VehicleOrderBatch` – Implements batch processing.
- `VehicleOrderBatchScheduler` – Supports scheduled execution of the batch process.

### Salesforce Flows

- `Auto_Assign_Dealer` – Automates dealer assignment.
- `Test_Drive_Reminder` – Supports test-drive reminder automation.

## ⚙️ Project Structure

```text
WhatNext-Vision-Motors/
│
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           ├── flows/
│           ├── objects/
│           └── triggers/
│
├── manifest/
│   └── package.xml
│
├── sfdx-project.json
├── package.json
└── README.md
```

## 🎯 Project Objective

To develop an organized and efficient vehicle dealership management solution using Salesforce, demonstrating practical implementation of CRM concepts, automation, Apex programming, and inventory management.

## 👩‍💻 Developed By

**Salesforce Project Team**

Developed as part of a Salesforce training project.

## 🔗 Repository

[WhatNext Vision Motors – GitHub](https://github.com/JoshnaMJ95/WhatNext-Vision-Motors)