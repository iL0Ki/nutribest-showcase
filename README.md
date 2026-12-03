<div align="center">
  <img src="assets/active-sprout.svg" width="84" height="84" alt="NutriBest Logo" />
  <h1>NutriBest</h1>
  <p><strong>Your personal nutrition coach and meal tracker.</strong></p>
  <p>
    <a href="https://nutribest-production.up.railway.app/app/login">Launch App</a> Â·
    <a href="https://nutribest-production.up.railway.app/app/privacy">Privacy Policy</a> Â·
    <a href="https://nutribest-production.up.railway.app/app/terms">Terms of Service</a>
  </p>
</div>

---

## Overview

**NutriBest** is a customer-only nutrition coaching, meal-planning, and food-tracking application. It runs as a **native Android app** (`com.nutribest.app`)â€”built on a hardened WebView shell with local meal reminder notifications and native camera/FileProvider support, **not a PWA**â€”backed by a hosted Node.js + SQLite API on Railway and also accessible in desktop and mobile web browsers.

---

## App Preview

| Today Dashboard | 4-Week Meal Plan | Coach Mill |
| :---: | :---: | :---: |
| <img src="screenshots/app-today.png" width="260" alt="NutriBest Today Screen" /> | <img src="screenshots/app-plan.png" width="260" alt="NutriBest 4-Week Plan Screen" /> | <img src="screenshots/app-coach.png" width="260" alt="NutriBest Coach Mill Screen" /> |
| **Daily Targets, Meals & Hydration** | **28-Day Menus & Weekly Structure** | **Context-Aware Nutrition Chat** |

| Smart Food Scanner | Profile & Preferences |
| :---: | :---: |
| <img src="screenshots/app-scan.png" width="260" alt="NutriBest Food Scanner Screen" /> | <img src="screenshots/app-profile.png" width="260" alt="NutriBest Profile Screen" /> |
| **Photo Analysis, Quick-Fill & Manual Entry** | **Food Preferences, Goals & Settings** |

---

## Features

### 1. Today Dashboard (`Today`)
- **Daily Targets (`Calories & Pace` & `Protein Target`):** Tracks daily calorie intake and protein/macro progress, displaying a clean empty state (`â€”` / `No target set`) until a daily target is configured.
- **Today's Meals & Recent Meal:** Displays Breakfast, Lunch, Dinner, and Snack cards alongside a one-tap **Recent Meal** shortcut and **+ Log a meal** action.
- **28-Day Plan Progress:** Tracks elapsed day and week within an active 4-week plan (`Day X of 28 Â· Week Y of 4`).
- **Hydration Target:** Interactive 8-glass daily water tracker (`+` / `-` controls).
- **Toggleable Meal History:** Expand or hide past logged days directly from the top-right **Meal History** / **Hide History** button.

### 2. 4-Week Personalized Meal Plan (`Plan`)
- **Structured 28-Day Menus:** Multi-week meal plans matched to body metrics, activity level, calorie target, and saved food preferences.
- **Week-by-Week Navigation:** Switch cleanly across `Overview`, `Week 1`, `Week 2`, `Week 3`, `Week 4`, and `Tip`.
- **Meal Replacements:** Swap individual meals in a saved week with calorie-matched alternatives or restore the original meal at any time.

### 3. Smart Food Scanner (`Scan`)
- **Photo-Based Meal Estimation:** Take a photo with the camera or pick one from your gallery to estimate dish name, ingredient weights in grams, calories, and macronutrients.
- **3-Step Review (`Scan â†’ Review â†’ Confirm`):** Review and adjust dish details and ingredient weights before saving a meal to your log.
- **Quick-Fill Plates & Manual Entry:** Log common plates in one tap or enter any meal manuallyâ€”even while AI scanning is paused.

### 4. Coach Mill (`Coach`)
- **Context-Aware AI Nutrition Chat:** Answers questions using your saved calorie target, today's logged meals, active 4-week plan, allergies, and food preferences.
- **Quick Questions & Category Pills:** Browse prompt presets across `All`, `Meal Plans`, `Dinner`, `Macros`, and `Grocery`, plus conversation starter pills.
- **Plan Generation & Coach Memory:** Build or refine a 4-week meal plan from chat, copy or clear your conversation, and inspect or update what Coach Mill remembers (such as cooking time and food budget).

### 5. Profile & Subscriptions (`Profile`)
- **Food Preferences & Body Metrics:** Configure diet preferences, allergies/restrictions, foods to avoid, goals, activity level, height, and measurements.
- **7-Day Free Trial & 30-Day Subscription:** New accounts start with a verified 7-day trial and can extend access in 30-day increments. When a plan expires, the account enters **read-only soft-lock mode**â€”preserving saved meal history and plans while pausing AI Coach and photo scanning until renewal.
- **Display & Meal Reminders:** Light/Dark mode toggle, text size (`Small`, `Medium`, `Large`), font selector, password management, hosted update checks, and customizable breakfast/lunch/dinner reminders.

---

## Architecture & Tech Stack

- **Android App (`com.nutribest.app`):** Native Android WebView shell loading the live hosted client, with native local meal reminder scheduling, system camera and photo picker integration via `FileProvider`, an offline recovery screen, and R8 minification.
- **Backend & Web Client:** Node.js (`>= 22.13`) HTTP server with built-in SQLite (`node:sqlite`), deployed on Railway in customer-only mode (`CUSTOMER_ONLY_API=true`).

---

> Public product showcase for NutriBest. Application source code is maintained privately.
