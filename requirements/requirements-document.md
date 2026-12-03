# Requirements Document - Online Food Ordering System

## 1. Purpose
This document lists the functional and non-functional requirements of the Online Food Ordering System (OFOS).

## 2. Scope
Customers register, browse menus, order, pay and track orders. Restaurant staff manage menus and orders. Administrators manage users, restaurants and reports. Real payment gateway integration, native mobile apps and delivery-route optimization are out of scope.

## 3. Elicitation techniques used
- Interviews with students acting as customers and with a local restaurant owner
- Questionnaire on ordering habits
- Analysis of existing food-ordering apps
- Brainstorming session

## 4. Functional requirements
| ID | Requirement |
|---|---|
| FR1 | The system shall let customers register, log in and reset passwords. |
| FR2 | The system shall display restaurants and menus with prices and images. |
| FR3 | The system shall support search and filtering by cuisine, price and rating. |
| FR4 | The system shall let customers add, edit and remove cart items. |
| FR5 | The system shall calculate totals, taxes and delivery fees. |
| FR6 | The system shall process online payments and confirm successful transactions. |
| FR7 | The system shall show real-time order status (placed, accepted, preparing, out for delivery, delivered). |
| FR8 | The system shall let restaurant staff manage menus and accept or reject orders. |
| FR9 | The system shall let admins manage users and restaurants. |
| FR10 | The system shall generate sales reports. |

## 5. Non-functional requirements
| ID | Category | Requirement |
|---|---|---|
| NFR1 | Performance | Pages load within 3 seconds under normal load. |
| NFR2 | Security | Passwords are encrypted and payments use secure channels. |
| NFR3 | Availability | 99% uptime during business hours. |
| NFR4 | Usability | A new user can place an order in under 5 minutes. |
| NFR5 | Scalability | Supports at least 500 concurrent users. |
| NFR6 | Compatibility | Works on current versions of major browsers and on mobile screens. |

## 6. Traceability to user stories
| Requirement | User story |
|---|---|
| FR1 | US-01 |
| FR2 | US-02 |
| FR3 | US-03 |
| FR4, FR5 | US-04 |
| FR6 | US-05 |
| FR7 | US-06 |
| FR8 | US-07, US-08 |
| FR9 | US-09 |
| FR10 | US-10 |
