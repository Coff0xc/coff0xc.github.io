# Year Heatmap Feature — Usage Guide

## ✅ Feature Complete

The contribution heatmap now supports:
- ✅ Display by calendar year (2026, 2025, 2024)
- ✅ Left/right arrow pagination to switch years
- ✅ Defaults to showing 2026
- ✅ Year and contribution total update live
- ✅ Restrained animation (no entrance animation, fast hover)

## 🎯 Current Status

**Dev server:** http://localhost:4321/coff0xcblog/

**Data status:**
- 📦 Using mock data (because the network can't reach GitHub)
- 📊 Full data generated for 3 years, 2024–2026
- 🎲 Randomly generated contribution counts (simulating a real scenario)

## 🚀 How to Test

### 1. **Refresh the Browser**
Visit the dev server and refresh the page: http://localhost:4321/coff0xcblog/

### 2. **Switch Years**
- Defaults to showing **2026**
- Click the **left arrow ◀** to switch to 2025
- Click the **right arrow ▶** to go back to 2026
- Keep clicking the left arrow to view 2024

### 3. **Check the Console Logs**
Open the browser developer tools (F12) and check the console:
```
Heatmap initialized with years: [2026, 2025, 2024] currentIndex: 0
Display updated: {year: 2026, total: 1921, ...}
```

Clicking a button will show:
```
Prev button clicked, currentIndex: 0
Display updated: {year: 2025, total: 1702, ...}
```

## 🔧 Network Issue Workarounds

Since the current network can't reach GitHub (`ETIMEDOUT`), there are two options:

### Option A: Use Mock Data (Current Option)

```bash
# Generate mock data
node scripts/generate-mock-calendar.js

# Build (skipping fetch-data)
npx astro build

# Or the dev server
npx astro dev
```

### Option B: Configure a Proxy to Reach GitHub

If you have a proxy, set the environment variables:

```bash
# Windows PowerShell
$env:HTTPS_PROXY="http://your-proxy:port"
npm run fetch-data

# Or add it to a .env file
HTTPS_PROXY=http://your-proxy:port
```

## 📂 Related Files

### Data File
- `src/data/github-data.json` - contains 3 years of contribution data

### Scripts
- `scripts/generate-mock-calendar.js` - generates mock data
- `scripts/fetch-github-data.mjs` - fetches real data from GitHub

### Components
- `src/components/ContributionHeatmap.astro` - heatmap component
- `src/scripts/heatmap.client.ts` - client-side interaction logic

### Styles
- `src/styles/global.css` - heatmap styles (`.heatmap-*` classes)

## 🎨 UI Features

### Navigation Controls
```
◀  2026  1,921 contributions  ▶
```

- **Left arrow (◀)** - view the previous year
- **Right arrow (▶)** - view the next year
- **Year display** - the year currently being viewed
- **Contribution total** - that year's total contribution count

### Heatmap
- **365/366 squares** - one for each day of the year
- **5 color levels** - Level 0–4 (no contributions to high contributions)
- **Hover tooltip** - shows the date and exact contribution count
- **Month labels** - months shown at the top

### Button States
- On 2026, the right arrow is disabled
- On 2024, the left arrow is disabled
- Disabled buttons show semi-transparent

## 🐛 Troubleshooting

### Problem 1: Button Clicks Do Nothing

**Check the console:**
```javascript
// You should see the init log
Heatmap initialized with years: [2026, 2025, 2024]

// Clicking a button should show
Prev button clicked, currentIndex: 0
```

**If there are no logs:**
1. Check whether the script loaded: `<script> import '../scripts/heatmap.client.ts'; </script>`
2. Clear the browser cache and refresh
3. Check that the elements exist: `document.getElementById('heatmap-prev')`

### Problem 2: Empty Data

```bash
# Regenerate the mock data
node scripts/generate-mock-calendar.js

# Check the data
cat src/data/github-data.json | grep contributionCalendars -A 5
```

### Problem 3: The Year Isn't 2026

Check the component initialization logic:
```typescript
// src/components/ContributionHeatmap.astro
const currentYear = 2026;
const defaultIndex = sortedCalendars.findIndex(cal => cal.year === currentYear);
```

## 📊 Data Structure

```json
{
  "contributionCalendars": [
    {
      "year": 2026,
      "total": 1921,
      "days": [
        {
          "date": "2026-01-01",
          "week": 0,
          "weekday": 4,
          "level": 2,
          "count": 5
        }
      ],
      "monthLabels": [
        { "week": 0, "month": 0 }
      ]
    }
  ]
}
```

## ✨ Suggestions for Later Optimization

1. **Keyboard navigation**: add left/right arrow key support
2. **URL parameter**: support `?year=2025` to jump straight to a year
3. **Animation polish**: add a fade in/out when switching years
4. **More years**: extend to 5 years or more
5. **Year picker**: a dropdown menu to jump quickly

---

**Current status:** ✅ Feature complete, running on mock data

**Visit:** http://localhost:4321/coff0xcblog/

**Refresh the browser to test year switching!** 🎉
