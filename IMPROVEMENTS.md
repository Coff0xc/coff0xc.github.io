# Project Improvements

## Improvements Overview

This update implements three key feature improvements:

### 1. Admin Audit Log

**Problem:** The admin panel (`/admin/`) had no audit trail for operations, so there was no way to track who did what and when.

**Solution:**
- Added a local audit log system that records all key operations
- Logs are stored in `localStorage` (key: `coff0xcblog_admin_audit`)
- Keeps the most recent 100 entries and automatically prunes older ones

**Operations recorded:**
- 🔑 **Login** - recorded when a token is saved (includes the verified GitHub username)
- 📝 **Publish** - recorded when a new article is published
- ✏️ **Update** - recorded when an existing article is updated
- 🗑️ **Clear token** - recorded when a token is cleared

**UI features:**
- Shows timestamps (localized to Chinese format)
- Shows the operation type and details
- Shows the acting user (when available)
- All logs can be cleared manually (with a confirmation prompt)

**Files changed:**
- `src/scripts/admin.client.ts` - added audit logic
- `src/pages/admin/index.astro` - added audit log UI
- `src/styles/global.css` - added audit log styles

---

### 2. Skills Page Detail View (Drawer / Sidebar)

**Problem:** The Skills page shows 18 skills with long descriptions that are hard to read. Jumping to a separate page for each skill would be tedious.

**Solution:**
- Implemented a side drawer component — click a skill row to see its full details
- No page navigation needed, so the experience stays smooth
- Supports several ways to close it (close button, clicking the overlay, ESC key)

**Features:**
- **Click any skill row** → drawer slides in from the right
- Shows the full description (truncated to 150 characters in the list)
- Shows all capability domain tags
- Shows the security boundary marker (Security Boundary / General)
- Smooth animated transition
- Responsive design (90% width on mobile)

**Interactions:**
1. Click a skill row → drawer opens
2. Click the `×` button → closes
3. Click the overlay → closes
4. Press `ESC` → closes

**Files changed:**
- `src/pages/skills/index.astro` - added drawer HTML and data binding
- `src/scripts/skills.client.ts` - new interaction logic
- `src/styles/global.css` - added drawer styles

---

## Technical Details

### Audit Log Data Structure

```typescript
interface AuditEntry {
  timestamp: string;        // ISO 8601 format
  action: 'login' | 'publish' | 'update' | 'token_clear';
  details: string;          // Operation details
  username?: string;        // GitHub username (when available)
}
```

### Skill Data Structure

```typescript
interface Skill {
  name: string;
  description: string;
  capabilityDomains: string[];
  securityBoundary: boolean;
}
```

---

## Design Principles

- **Stay consistent** - follow the existing design system (colors, fonts, spacing)
- **No AI visual clichés** - avoid generic AI design styles, keep it professional and restrained
- **Accessibility** - support keyboard navigation and focus states
- **Performance first** - CSS animations use `transform` rather than `left/right`
- **Responsive** - mobile-friendly

---

## Usage

### Admin Audit Log

1. Visit `/admin/`
2. Scroll to the bottom to find the "Audit Log" section
3. All operations are recorded automatically
4. Click "Clear Log" to delete all records

### Skills Page Detail View

1. Visit `/skills/`
2. Click any skill row
3. The side drawer slides out with the full information
4. Close it any of the ways listed above

---

## Security Considerations

### Audit Log
- Logs are stored only in the client-side `localStorage`
- They contain no sensitive information (the token value itself is never recorded)
- The user can clear them at any time
- They are never sent to any server

### Admin Panel
- Still relies on GitHub PAT authentication
- No server-side authentication (a static-site limitation)
- The `/admin/` page is marked `noindex` so search engines don't index it
- Rotate the PAT regularly

---

## Build Verification

```bash
npm run build
```

✅ Type checking passed  
✅ No errors or warnings  
✅ All pages generated successfully

---

## Browser Compatibility

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

Features required:
- CSS `color-mix()` (the audit log is not a critical feature, so it degrades gracefully)
- `localStorage`
- ES6+ JavaScript
