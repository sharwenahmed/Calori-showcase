# Calori — Portfolio Showcase

> **Note:** Calori's source code is private while the app is being prepared for a commercial App Store release. This repository is a public portfolio showcase only — it contains screenshots, a feature overview, and a high-level architecture summary. It does not contain the app's source code.

## About Calori

Calori is a cross-platform calorie and nutrition tracking app built with Expo and React Native, backed by Supabase. It helps people understand what they eat each day: after signing in and completing a short personalized onboarding flow that sets daily calorie and macro targets, users log meals throughout the day and see their daily progress at a glance — calories remaining, protein, carbohydrates, fat, and fibre against their personal targets.

Food can be added in several ways: searching a food database, scanning a product barcode, or scanning a meal photo with AI to get an editable nutrition estimate. Weight, BMI, and activity trends are tracked over time so progress is easy to review by week, month, or year.

## Features

- **Home dashboard** — daily nutrition summary with calories remaining and macro progress against personal targets
- **Daily food log & activity** — meals organized by breakfast, lunch, dinner, and snacks, with per-food calories and macros
- **Weight progress chart** — weight, BMI, and activity trends with weekly, monthly, and yearly views
- **Detailed nutrition** — a complete daily view showing detail coverage and a full nutrient summary
- **Food search** — search Canadian and USDA foods, with favourite and recent matches
- **Serving & nutrition review** — adjust serving amount and unit, choose the meal, and review calculated nutrition before saving
- **Barcode product review** — scan a barcode and review the matched product before logging it
- **AI meal scanner** — take or choose a meal photo and get an editable nutrition estimate
- **Personalized onboarding** — a short guided setup that builds starting calorie and macro targets from a few answers

## Screenshots

### Home dashboard

<img src="docs/screenshots/01-dashboard.png" alt="Calori home dashboard" width="320">

Daily dashboard: calories remaining and macro progress for today.

### Daily food log

<img src="docs/screenshots/02-meal-log.png" alt="Calori daily food log" width="320">

Food log: breakfast, lunch, dinner, and snacks with per-food calories.

### Weight progress

<img src="docs/screenshots/03-progress.png" alt="Calori weight progress" width="320">

Progress: weight, BMI, and activity trends over time.

### Detailed nutrition

<img src="docs/screenshots/04-nutrition.png" alt="Calori detailed nutrition" width="320">

Detailed nutrition: complete daily summary and detail coverage.

### Food search

<img src="docs/screenshots/05-food-search.png" alt="Calori food search" width="320">

Food search: search Canadian and USDA foods with favourite and recent matches.

### Serving & nutrition review

<img src="docs/screenshots/06-food-detail.png" alt="Calori serving and nutrition review" width="320">

Serving review: adjust the serving and review calculated nutrition before saving.

### Barcode product review

<img src="docs/screenshots/07-barcode-review.png" alt="Calori barcode product review" width="320">

Barcode review: confirm the scanned product before logging it.

### AI meal scanner

<img src="docs/screenshots/08-ai-meal-scan.png" alt="Calori AI meal scanner" width="320">

AI meal scanner: scan a meal photo for an editable nutrition estimate.

### Personalized onboarding

<img src="docs/screenshots/10-onboarding.png" alt="Calori onboarding" width="320">

Onboarding: a short guided setup for personalized calorie and macro targets.

## Technical architecture

- **Frontend:** Expo / React Native cross-platform mobile app, written in TypeScript
- **Backend:** Supabase for authentication, database, and user data (profiles, onboarding targets, meal logs, and weight history)
- **Food data:** searchable food database (Canadian and USDA foods, as shown in the food search screenshot)
- **Barcode scanning:** product lookup by barcode with a review step before logging (the barcode screenshot shows product data sourced from Open Food Facts)
- **AI meal scanning:** meal-photo analysis that returns an editable nutrition estimate; as shown in the screenshot, the photo is compressed and sent for analysis and is not saved by the app

## About the author

**Sharwen Ahmed** — BSc student concentrating in Computer Science at Saint Mary's University, graduating April 2027, based in Halifax, Nova Scotia.

- GitHub: [github.com/sharwenahmed](https://github.com/sharwenahmed)
- LinkedIn: [linkedin.com/in/sharwen-ahmed-90a991360](https://www.linkedin.com/in/sharwen-ahmed-90a991360/)
