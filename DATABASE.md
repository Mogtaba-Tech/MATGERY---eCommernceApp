# Database Design

## Overview

MATGERY uses Cloud Firestore as its remote database and local storage for selected user data.

This document is a **high-level design summary**, not a verified export of the production Firestore schema. Confirm collection names, field types, and security rules against the Firebase project before using it as an implementation specification.

## Identified Data Areas

| Data area | Purpose | Storage |
|---|---|---|
| Users | User profiles and role information | Cloud Firestore |
| Products | Product information, categories, prices, options, and image references | Cloud Firestore |
| Categories | Product grouping and navigation | Cloud Firestore (if stored separately) |
| Banners | Promotional banner content and image references | Cloud Firestore |
| Orders | Customer orders and order status | Cloud Firestore |
| Cart | Customer's selected products | Hive / application state |
| Favorites | Products saved by the customer | Hive / application state |

## User Data

Known application behavior includes user roles such as:
- `user`
- `admin`

A user record may need to represent profile information and authorization role. Confirm the exact field names and document ID strategy in the implementation.

## Product Data

The product feature supports information such as:
- Product name, including Arabic and English values.
- Price.
- Description.
- Category.
- Product image URL.
- Three distinct sizes (current form validation requirement).
- Three valid hexadecimal color values (current form validation requirement).

The exact Firestore field names and nested structure must be verified from the current model and repository implementation.

## Orders

The application uses the following order-status values:

- `Pending`
- `Confirmed`
- `Shipped`
- `Delivered`

The current delivery-fee value identified during development is `0.0`. Confirm whether this remains the production rule.

## Banners

The admin banner feature supports banner text and an image. The application is intended to support multiple banners.

## Local Storage

Hive is used for selected local persistence, including cart and favorites. The known cart box name is `matgery_cart`. Confirm the current box names, adapters, and stored object format from the application code.

## Security Considerations

- Enforce access control with Firestore Security Rules.
- Do not rely only on hiding admin screens in the UI.
- Validate user ownership when reading or changing private user data and orders.
- Restrict product and banner writes to authorized administrators.
- Never publish service-account credentials or private keys.
