# API

## Overview

The **public API** gives external systems read (and optionally write) access to club data, for example a club website showing flights of the day, a dashboard, or a financial export. Requests are authenticated with an **API token** that a club admin creates in the GlidingApp. Every club has its own API address, so a token only gives access to the data of that club.

The endpoints, parameters and example responses are documented in the [Postman documentation](https://documenter.getpostman.com/view/25434528/2s8ZDX5PRi). This page explains how to get access and how requests are structured.

To let members sign in on your own website with their GlidingApp account, use [Single Sign-On](/pages/connect/sso.md) instead of the API.

## Core Concepts

### 1. API address

Each club has its own address. Replace `<club>` with the club name used in the GlidingApp web address (for example `acvz` in `acvz.gliding.app`). The endpoint then becomes `https://admin.gliding.app/club/<club>/api/`.

### 2. API tokens

An **API token** identifies the application calling the API. Send it in the `X-API-Key` header with every request.

| Parameter | Description | Example |
|---|---|---|
| **Name** | Label to recognise the application | "Club website" |
| **Scope** | "read" allows retrieving data only, "read/write" also allows changes | "read" |

```
GET /club/<club>/api/days/
X-API-Key: <token>
```

Use the "read" scope unless the application must change data. Create a separate token per application, so a single token can be removed without affecting others.

:::warning Token visibility
The full token is only shown for a few minutes after it is created. Copy it immediately and store it on the server of the application. Never place a token in browser code or a public repository.
:::

### 3. Available data

The public API covers the main club data sets. See the Postman documentation for the exact endpoints and fields.

We develop the API according to needs of the club. So if you are missing a vital endpoint, please let us know and we will add this for you.