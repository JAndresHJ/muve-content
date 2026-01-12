# Muve — Content Management Guide

This repository contains the **editable content** used by the Muve website.
Changes made here are reflected automatically in the application without redeploying.

---

## 📦 Packages (`packages.json`)

Packages represent paid class bundles that users can purchase.

### Package Fields

| Field           | Type     | Required | Description                                         |
| --------------- | -------- | -------- | --------------------------------------------------- |
| id              | string   | ✅       | Unique identifier. Do not change once created.      |
| name            | string   | ✅       | Display name shown to users.                        |
| description     | string   | ✅       | Long description explaining the package benefits.   |
| total_classes   | number   | ✅       | Total number of classes included.                   |
| price_mxn       | number   | ✅       | Price in Mexican Pesos (MXN).                       |
| validity_days   | number   | ✅       | Number of days the package is valid after purchase. |
| stripe_price_id | string   | ✅       | Stripe price identifier (used at checkout).         |
| summary         | string[] | ✅       | Short bullet points shown on the card.              |
| features        | string[] | ❌       | Detailed list of benefits.                          |
| ctaText         | string   | ✅       | Call-to-action button text.                         |
| badge           | string   | ❌       | Small badge (e.g. “¡Solo $99!”).                    |
| isMostPopular   | boolean  | ❌       | Highlights the package visually.                    |
| isLimited       | boolean  | ❌       | Marks the package as limited-time.                  |
| variant         | string   | ❌       | Visual style: `default`, `featured`, or `promo`.    |

---

## 🎁 Promotions (`promotions.json`)

Promotions follow the **same structure as packages**, but are typically:

- Limited time
- Lower price
- Only for new or specific users

All fields work exactly the same as in `packages.json`.

### Important Notes

- Promotions can expire by simply removing them from the file.
- Do NOT reuse `id` values from past promotions.

---

## 🗓️ Class Schedule (`schedule.json`)

Defines the **weekly recurring class schedule**.

This file does **NOT** store reservations or availability.
Those values are calculated automatically by the application.

### Schedule Fields

| Field    | Type   | Required | Description                                      |
| -------- | ------ | -------- | ------------------------------------------------ |
| timezone | string | ✅       | Timezone for the schedule (e.g. America/Cancun). |
| classes  | array  | ✅       | List of weekly recurring classes.                |

---

### Class Object Fields

| Field      | Type   | Required | Description                                  |
| ---------- | ------ | -------- | -------------------------------------------- |
| id         | string | ✅       | Unique identifier for the class slot.        |
| title      | string | ✅       | Class name (Pilates Mat, Yoga, Barre, etc.). |
| coach      | string | ✅       | Instructor name displayed to users.          |
| weekDay    | number | ✅       | Day of the week (1 = Monday, 7 = Sunday).    |
| startTime  | string | ✅       | Start time in 24h format (HH:mm).            |
| endTime    | string | ✅       | End time in 24h format (HH:mm).              |
| totalSpots | number | ✅       | Maximum number of students allowed.          |

---

### What Is Calculated Automatically (Not Editable)

The following values are **not stored in JSON** and are computed by the system:

- Available spots
- Whether a class is full
- Whether a user has reserved the class

---

## ✅ Best Practices

- Always keep `id` values unique.
- Do not delete or rename fields.
- Time format must always be `HH:mm`.
- Week starts on **Monday (1)**.
- Save files as valid JSON (no trailing commas).

---

## 🚀 Publishing Changes

1. Edit the JSON file
2. Commit the changes
3. The website will update automatically within seconds

No deployment required.

---

If you have any questions, contact the Muve development team.
