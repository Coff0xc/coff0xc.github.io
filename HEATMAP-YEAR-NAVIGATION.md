# Contribution Heatmap — Browse by Year

## 🎯 Feature Overview

The heatmap now displays by **calendar year** instead of "the past 365 days", and provides **pagination** to view contribution data for different years.

## ✨ Key Improvements

### 1. **Data Organized by Year**
- ✅ Shows complete calendar years (2026, 2025, 2024, etc.)
- ✅ Automatically fetches data for the most recent 3 years
- ✅ Each year is stored and displayed independently

### 2. **Pagination Navigation**
- ✅ Left/right arrow buttons to switch years
- ✅ Shows the current year and that year's total contribution count
- ✅ Buttons automatically disable at the boundaries
- ✅ Defaults to the latest year

### 3. **Restrained Visual Design**
- ✅ Removed all entrance animations (renders directly)
- ✅ Simplified hover effect (scale 1.25, no rotation)
- ✅ Removed the tooltip pop-in animation
- ✅ Unified card style (consistent with the other modules)
- ✅ Fast transitions (0.12s ease-out)

## 📂 Files Changed

### 1. **Data Fetch Script**
`scripts/fetch-github-data.mjs`
- Added `fetchContributionCalendarForYear(year)` - fetches data for a given year
- Added `fetchContributionCalendars()` - fetches multiple years in parallel
- Changed the data structure: `contributionCalendar` → `contributionCalendars[]`

### 2. **Component Updates**
`src/components/ContributionHeatmap.astro`
- Takes a `calendars[]` array instead of a single calendar
- Renders multiple years of data (hidden by default, the current year shown via the `.active` class)
- Added year navigation controls (previous-year / next-year buttons)

`src/components/ActivitySection.astro`
- Updated the Props interface to take a `calendars` array
- Passes it to ContributionHeatmap

`src/pages/index.astro`
- Updated the data passed down: `contributionCalendars` instead of separate `days/monthLabels/total`

### 3. **Client Script**
`src/scripts/heatmap.client.ts` (new)
- Year-switching logic
- Button state management (disabled/enabled)
- Tooltip display logic
- i18n support (Chinese/English switching)

### 4. **Style Updates**
`src/styles/global.css`
- Added `.heatmap-controls` - navigation control container
- Added `.heatmap-nav-btn` - arrow button styles
- Added `.heatmap-year-display` - year and total display
- Added `.heatmap-container` - year data container
- Added `.heatmap-year-data` - a single year's data (hidden by default, `.active` shows it)
- Removed all animation effects (`animation`, `@keyframes`)
- Simplified transition effects

## 🎨 UI Design

```
┌─────────────────────────────────────────────────────┐
│ Contribution Activity                               │
│ GitHub activity by year                             │
│                                                     │
│              ◀  2026  1,234 contributions  ▶       │
├─────────────────────────────────────────────────────┤
│ Jan  Feb  Mar  Apr  May  Jun  Jul  Aug  Sep  Oct…  │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│ ▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢▢ │
│                                                     │
│ Less  ▢ ▢ ▢ ▢ ▢  More                              │
└─────────────────────────────────────────────────────┘
```

## 🚀 How to Use

### User Actions
1. **View the current year** - defaults to the latest year (2026)
2. **Switch to the previous year** - click the left arrow ◀
3. **Switch to the next year** - click the right arrow ▶
4. **View detailed data** - hover a square to see the date and contribution count

### Automatic Behavior
- First load shows the latest year
- Arrow buttons disable when the earliest/latest year is reached
- Smooth fade in/out when switching years (0.3s)
- Contribution total updates live

## 📊 Data Structure

### GitHub Data JSON
```json
{
  "contributionCalendars": [
    {
      "year": 2026,
      "total": 1234,
      "days": [
        { "date": "2026-01-01", "week": 0, "weekday": 3, "level": 2, "count": 5 }
      ],
      "monthLabels": [
        { "week": 0, "month": 0 }
      ]
    },
    {
      "year": 2025,
      "total": 987,
      "days": [...],
      "monthLabels": [...]
    }
  ]
}
```

## ⚡ Performance Optimization

### 1. **Removed Animation Overhead**
- ❌ 365-square entrance animation (was ~2.6 seconds)
- ❌ Continuous breathing/pulse animations (ongoing CPU use)
- ❌ Tooltip pop-in animation
- ✅ Only the essential hover zoom remains (0.12s)

### 2. **Efficient Switching**
- Uses CSS `display: none` to hide inactive years
- Applies the `opacity` transition only to the active year
- Avoids reflow, triggers only repaint

### 3. **On-Demand Loading**
- Fetches only the most recent 3 years of data (configurable)
- Fetches in parallel with `Promise.allSettled`
- One year failing doesn't affect the others

## 🔧 Configuration Options

### Fetch More Years
Edit `scripts/fetch-github-data.mjs:165`:
```javascript
const years = [currentYear, currentYear - 1, currentYear - 2]; // Change to 4 years
```

### Change the Default Display Year
Modify `src/components/ContributionHeatmap.astro:67`:
```astro
{sortedCalendars.map((cal, index) => {
    // index === 0 shows the latest, index === sortedCalendars.length - 1 shows the earliest
    const isDefault = index === 0; // Change to other logic
})}
```

## 🎯 Comparison: Before vs. After

| Feature | Before | After |
|------|--------|--------|
| Time range | Past 365 days (rolling window) | Complete calendar years (2026, 2025, etc.) |
| Navigation | None, only one time period viewable | Left/right arrow pagination |
| Entrance animation | 365 squares staggered in (~2.6s) | No animation, renders directly |
| Hover effect | scale(1.4) | scale(1.25) |
| Tooltip | Pop-in animation (0.15s) | Shows instantly |
| Data updates | Refetched on every build | Multiple years fetched in one pass |
| Visual style | Decorative (gradients, shadows, glow) | Restrained and clean (unified design language) |

## ✅ Completion Status

- ✅ Year-based data fetching
- ✅ Multi-year storage structure
- ✅ Pagination UI component
- ✅ Client-side switching logic
- ✅ All entrance animations removed
- ✅ Hover effect simplified
- ✅ Visual style unified
- ✅ TypeScript type safety
- ✅ Responsive design
- ✅ i18n support

---

**Visit:** http://localhost:4321/coff0xcblog/

Refresh the browser to see the new browse-by-year feature!
