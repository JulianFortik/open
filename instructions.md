Okta Troubleshooting Toolbox — Implementation Spec v1.0
Overview
A single-file HTML application injected into Okta's admin page via a bookmarklet. It floats as a draggable iframe panel with 8 tool tabs for user/group/device troubleshooting. No external dependencies, no files on disk, no API tokens — it reuses the existing Okta session via parent.fetch().

Section A: Architecture & Constraints
A1. Delivery mechanism
The bookmarklet (a javascript: URL) creates an <iframe> with a data:text/html, URI containing the entire application (HTML + CSS + JS minified into one self-contained HTML string).

Checkpoint A1.1 — Iframe creation:

Iframe element exists in DOM with id="okta-toolbox-frame"  →  PASS
Iframe src is data:text/html,...                          →  PASS
Iframe style: fixed, right:20px, top:80px, z-index:999999 →  PASS
Checkpoint A1.2 — Iframe blocking (CSP):

document.getElementById('okta-toolbox-frame') exists       →  PASS/FAIL
If FAIL: browser's Content-Security-Policy blocks data: URIs.
Fix: Use <script> injection instead of iframe. Generate a <script> tag
that builds the HTML in memory via document.createElement and
document.body.appendChild (bypasses CSP frame-src restrictions).
A2. Auth mechanism
All Okta API calls use parent.fetch(url) from inside the iframe. This inherits the parent page's cookies automatically. No CORS issues because same origin.

Checkpoint A2.1 — Auth works:

parent.fetch('/api/v1/users/me') returns 200 with profile  →  PASS
parent.fetch('/api/v1/users/me') returns 401               →  FAIL
If FAIL: reason is either:
  a) User is not logged into Okta (session expired)
  b) Iframe's origin differs from Okta page origin
     (check iframe.contentWindow.location.origin vs parent.location.origin)
A3. Injected page detection
The bookmarklet must only run on Okta admin pages. On first click, check for existing iframe (prevent duplicates).

document.getElementById('okta-toolbox-frame') exists  →  exit early (already loaded)
parent.location.hostname includes '.okta.com'         →  FAIL
If FAIL: user is not on an Okta page. Show alert and exit.
Optional: also check parent.document.querySelector('[data-se="admin"]')
Section B: Browser Support
Target: Edge (Chromium-based, government standard).

Must work in:

Edge 120+ (Chromium 120+)
Chrome 120+
Firefox 120+
Not tested: Safari, IE11.

Section C: File Structure
Single file: okta-toolbox.html (~2500-3000 lines)

okta-toolbox.html
├── HTML (~100 lines)
│   ├── Title bar (close/minimize, drag handle)
│   ├── Search bar (autocomplete, icon)
│   ├── Tab bar (8 buttons with icons)
│   ├── Content container (8 tab panels)
│   ├── Footer (status, timing)
│   ├── Settings modal
│   └── Toast container
│
├── CSS (~250 lines)
│   ├── CSS custom properties (colors, spacing)
│   ├── Reset / base typography
│   ├── Title bar (+ drag behavior)
│   ├── Tab navigation
│   ├── Search bar + autocomplete dropdown
│   ├── Card components (user card, group card)
│   ├── Diff display (additions/removals highlighting)
│   ├── Loading spinner / skeleton
│   ├── Toast notifications
│   ├── Settings modal
│   ├── Scrollbar styling (dark theme)
│   └── Animations (slide, fade, height transitions)
│
└── JavaScript (~1200-1500 lines)
    ├── Section 1: Config & Constants
    ├── Section 2: Okta API client
    ├── Section 3: Group analysis engine
    ├── Section 4: UI Renderers (one per tab)
    ├── Section 5: Autocomplete engine
    ├── Section 6: Search & filter system
    ├── Section 7: Hotkey system
    ├── Section 8: Panel management (drag, position)
    ├── Section 9: Data persistence (localStorage)
    ├── Section 10: Export functions (CSV, clipboard)
    ├── Section 11: Error handling & rate limiting
    ├── Section 12: Tab system
    ├── Section 13: Bulk operations
    └── Section 14: Utility functions
Section D: Okta API Client
All API calls go through a single wrapper function.

D1. Endpoints Called
Endpoint	Method	Returns	Used By
/api/v1/users/${login}	GET	User profile (status, manager, dept, phone, title)	Deep Dive, Compare, Org Chart, Bulk
/api/v1/users/${id}/groups	GET	Array of groups user belongs to	Deep Dive, Compare, Bulks
/api/v1/users/${id}/factors	GET	MFA factors enrolled	Deep Dive, MFA Tab
/api/v1/users/${id}/factors/catalog	GET	Available MFA factors	MFA Tab
/api/v1/users/${id}/sessions	GET	Active sessions count	Deep Dive
/api/v1/users/${id}/appLinks	GET	Assigned app links	App Access Tab
/api/v1/users/${id}/roles	GET	Admin roles	Deep Dive
/api/v1/groups/${id}	GET	Group details, description	Group Explorer
/api/v1/groups/${id}/users	GET	Group members (paginated)	Group Explorer
/api/v1/devices	GET	Enrolled devices list	MFA Tab
/api/v1/devices/${id}	GET	Device details + compliance	MFA Tab
/api/v1/logs?filter=...	GET	Event log entries	Events Tab, Recent Changes
/api/v1/users/${id}/lifecycle/deactivate	GET	(read-only check, never POST)	-
D2. Wrapper: authenticatedFetch(url)
async function authenticatedFetch(url, options = {}) {
  // A2.1: Check if we're in iframe
  if (window.parent === window) throw new Error('Not running inside iframe');
  
  // Perform fetch against parent origin
  const fullUrl = parent.location.origin + url;
  const response = await parent.fetch(fullUrl, {
    credentials: 'include',
    headers: { 'Accept': 'application/json', ...options.headers },
    ...options
  });
  
  // D2a: Handle 401 (session expired)
  if (response.status === 401) {
    showToast('Session expired. Please refresh Okta page.', 'error');
    throw new Error('SESSION_EXPIRED');
  }
  
  // D2b: Handle 404 (user/group not found)
  if (response.status === 404) {
    return { notFound: true, resource: url };
  }
  
  // D2c: Handle 429 (rate limited)
  if (response.status === 429) {
    const retryAfter = parseInt(response.headers.get('Retry-After') || '10');
    showToast(`Rate limited. Retrying in ${retryAfter}s...`, 'warning');
    await sleep(retryAfter * 1000);
    return authenticatedFetch(url, options); // retry
  }
  
  // D2d: Check rate limit headers
  const remaining = parseInt(response.headers.get('x-rate-limit-remaining') || '100');
  if (remaining < 10) {
    showToast(`Rate limit low: ${remaining} remaining`, 'warning');
  }
  
  // D2e: Handle pagination (Link header)
  const linkHeader = response.headers.get('Link');
  const data = await response.json();
  
  if (linkHeader && linkHeader.includes('rel="next"')) {
    // Extract next URL from Link header and recurse
    const nextUrl = extractNextUrl(linkHeader);
    const nextData = await authenticatedFetch(nextUrl);
    return data.concat(nextData);
  }
  
  return data;
}
Checkpoint D2.1 — API call flow:

User searches email "jason.smith@company.com"
  → authenticatedFetch('/api/v1/users/jason.smith@company.com')
  → parent.fetch(...)
  → Response status code: _____
  → Response includes profile data: YES/NO
  → If NO at any step, stop and diagnose the response
D3. Pagination
Okta paginates at 200 items per page. The Link header in responses contains the next page URL. The wrapper must recursively follow it until no rel="next" Link header.

Patience: For groups with 1000+ members, expect multiple page fetches. Show a progress indicator.

D4. Response Caching
Cache results in a JavaScript Map with TTL:

const cache = new Map();
const CACHE_TTL = 30000; // 30 seconds

function cacheResult(key, data) {
  cache.set(key, { data, timestamp: Date.now() });
}
function getCachedResult(key) {
  const entry = cache.get(key);
  if (!entry) return null;
  if (Date.now() - entry.timestamp > CACHE_TTL) {
    cache.delete(key);
    return null;
  }
  return entry.data;
}
Cache keys are the full URL path. Cache is cleared on tab switch or explicit refresh.

Section E: UI Theme & Variables
E1. CSS Custom Properties
:root {
  --bg-primary: #1c1c1e;
  --bg-surface: #2c2c2e;
  --bg-elevated: #3a3a3c;
  --bg-hover: #4a4a4c;
  --text-primary: #f5f5f7;
  --text-secondary: #86868b;
  --text-tertiary: #636366;
  --accent: #0a84ff;
  --accent-hover: #409cff;
  --danger: #ff453a;
  --success: #30d158;
  --warning: #ff9f0a;
  --border: #48484a;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --font-stack: -apple-system, 'SF Pro Text', 'Segoe UI Variable', 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
  --shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 12px;
  --spacing-lg: 16px;
  --spacing-xl: 24px;
}
E2. Layout
┌────────────────────────────────────────────┐
│  Title Bar                    _ □ ×       │  height: 36px
├────────────────────────────────────────────┤
│  Search [___________________________ 🔍]  │  height: 40px
├────────────────────────────────────────────┤
│  Tab1 │ Tab2 │ Tab3 │ Tab4 │ Tab5 │ ...   │  height: 44px
├────────────────────────────────────────────┤
│                                            │
│         Content Area (flex-grow)           │
│         Scrollable (overflow-y: auto)      │
│                                            │
├────────────────────────────────────────────┤
│  Status: Connected  |  ⏱ 2s  |  v1.0     │  height: 24px
└────────────────────────────────────────────┘
Dimensions: Width: 480px (fixed). Height: 600px (fixed). The panel is draggable via the title bar. Close button (×) removes the iframe from DOM. Minimize (_) hides it (style.display='none' — toggled by hotkey too).

E3. Dark Theme Notes
Scrollbar uses thin, dark styling (scrollbar-width: thin in Firefox)
Inputs are dark with light text
Links are accent blue
Selected/highlighted rows use subtle accent background
All cards have rounded corners and subtle border
Section F: Tab Implementations
Tab 1: 👤 User Deep Dive
Search: Single autocomplete text input. As user types, authenticatedFetch('/api/v1/users?q=' + encodeURIComponent(query)) returns matching users. Show dropdown with email + name.

When user selected:

authenticatedFetch('/api/v1/users/{login}')                       → profile
authenticatedFetch('/api/v1/users/{id}/groups')                   → groups[]
authenticatedFetch('/api/v1/users/{id}/factors')                  → factors[]
authenticatedFetch('/api/v1/users/{id}/factors/catalog')          → availableFactors[]
authenticatedFetch('/api/v1/users/{id}/sessions')                 → sessions[]
authenticatedFetch('/api/v1/devices?filter=user.id eq "{id}"')    → devices[]
authenticatedFetch('/api/v1/users/{id}/appLinks')                 → appLinks[]
authenticatedFetch('/api/v1/users/{id}/roles')                    → adminRoles[]
Rendered card sections:

Header row: Name (large), Status badge (ACTIVE/SUSPENDED/LOCKED OUT/DEPROVISIONED — color-coded), Email
Contact row: Phone number, Mobile phone (from user profile)
Org row: Department, Title, Manager (linked — clicking loads that user's card)
Dates: Created, Last login (relative time, e.g. "2 hours ago")
Groups section:
Count: "12 groups"
Filter input: type to filter visible groups
Each group displays with its auto-detected badge icon and label
Recently added groups highlighted green with "+ N days ago"
Recently removed groups highlighted red with "- N days ago"
Click group → switch to Group Explorer tab with that group loaded
MFA section:
Factor type, status (Active/Inactive), last used timestamp
Devices section:
Device name, OS version, compliance status (green/red), last check-in
Apps section:
App name, last accessed, assigned directly or via group
Actions row:
[Copy as Text] [Copy as JSON] [Export CSV]
Checkpoint F1.1 — User search:

Query typed: "jason"                                             → PASS
Autocomplete dropdown appears with matching users                → PASS
Click user → authenticatedFetch('/api/v1/users/{login}') called  → PASS
Profile returned with fields: login, id, status, profile         → PASS
Status field matches expected values: ACTIVE/SUSPENDED/LOCKED_OUT → PASS
If FAIL at any step: check autocomplete debounce, API response format, user ID extraction
Checkpoint F1.2 — Group loading:

authenticatedFetch('/api/v1/users/{id}/groups') returns array     → PASS
Each group has: id, profile.name, profile.description             → PASS
Description field may be null → handle gracefully (show "No description") → PASS
If FAIL: check endpoint, check user exists, check group visibility
Tab 2: 📊 Group Explorer
Search: Autocomplete against groups: authenticatedFetch('/api/v1/groups?q=' + query).

When group selected:

authenticatedFetch('/api/v1/groups/{id}')               → group details
authenticatedFetch('/api/v1/groups/{id}/users')          → members[] (paginated)
authenticatedFetch('/api/v1/groups/{id}/users?limit=200') → first 200
Rendered sections:

Group info card: Name, Description, Created, Last updated, Type (OKTA_GROUP/APP_GROUP/BUILT_IN), Source (Active Directory / Okta)
Nesting card:
Parent groups (groups that contain this group)
Child groups (groups this group contains)
Each is clickable → loads that group
Members table:
Columns: Name, Email, Status, Groups (quick summary of their other relevant groups)
Pagination at bottom (200 per page, page controls)
Filter input: type to filter visible members by name/email
Click row → load that user in User Deep Dive
Recently Added / Removed:
Query /api/v1/logs?filter=eventType eq "group.user_membership.add" AND target.id eq "{groupId}"&limit=5
Query /api/v1/logs?filter=eventType eq "group.user_membership.remove" AND target.id eq "{groupId}"&limit=5
Display as two lists with timestamps
Actions: [Export Members CSV]
Checkpoint F2.1 — Group search:

Query typed: "FW_"                                                → PASS
Autocomplete shows groups matching "FW_"                         → PASS
Click group → authenticatedFetch('/api/v1/groups/{id}') called   → PASS
Group details returned with profile.name, profile.description     → PASS
If FAIL: check group API endpoint, check query parameter name
Checkpoint F2.2 — Group member loading:

authenticatedFetch('/api/v1/groups/{id}/users') returns array    → PASS
Each member has: id, profile.login, profile.displayName, status  → PASS
If 0 members and group exists: group may be empty (show message, not error)
If FAIL: check pagination, check group has members
Tab 3: 🔐 MFA & Devices
Single user search (autocomplete, same as Tab 1).

authenticatedFetch('/api/v1/users/{id}/factors')             → factors[]
authenticatedFetch('/api/v1/users/{id}/factors/catalog')     → availableFactors[]
authenticatedFetch('/api/v1/devices?filter=user.id eq "{id}"') → devices[]
Rendered sections:

MFA Status header: ENROLLED / NOT_ENROLLED / PARTIAL
Enrolled factors table:
Factor type (Okta Verify, SMS, Security Question, WebAuthn, FIDO2)
Status (Active, Inactive)
Last verified timestamp (relative)
Device name (for Okta Verify)
Phone number (for SMS)
Available (not enrolled) factors: Grayed out list from catalog
Devices table:
Device name
Platform (Windows/iOS/Android/macOS)
OS version
Compliance status: green "COMPLIANT" or red "NON-COMPLIANT" + reason
Last compliance check (relative time)
Disk encryption status, antivirus status, firewall status (if available from Okta Device Trust)
Click → expand for more detail
Checkpoint F3.1 — Factor loading:

authenticatedFetch('/api/v1/users/{id}/factors') returns array  → PASS
Each factor has: factorType, status, created, lastVerified       → PASS
factorType values: "okta_verify", "sms", "security_question", "webauthn", "fido2" → PASS
If FAIL: check user exists, check user has factors enrolled
Tab 4: 📋 Recent Events
Top filters:

User input (autocomplete, single user)
Event type dropdown (ALL, LOGIN, LOGIN_FAILURE, GROUP_ADD, GROUP_REM, MFA_RESET, PASSWORD_CHANGE, DEVICE_ENROLL, APP_AUTH, USER_SUSPEND, USER_ACTIVATE, USER_DEACTIVATE, ADMIN_ROLE_ASSIGN)
Time range dropdown (Last 24h, Last 7d, Last 30d, Custom)
Apply button
API call:

let filter = `(actor.id eq "${userId}" or target.id eq "${userId}")`;
if (eventType !== 'ALL') filter += ` and eventType eq "${eventType}"`;
// Time filter added to URL params
authenticatedFetch(`/api/v1/logs?filter=${encodeURIComponent(filter)}&limit=50&sortOrder=DESCENDING`);
Rendered table:

Timestamp (formatted, relative tooltip)
Event type (with icon)
Target (what was affected)
Details (IP address, specific info per event type)
Actor (who did it, if applicable)
Pagination: Next/Prev page buttons. Okta log pagination uses cursor-based — handle via next Link header or after query param.

Actions: [Download CSV], [Copy Row]

Checkpoint F4.1 — Event loading:

authenticatedFetch('/api/v1/logs?filter=...') returns array     → PASS
Each event has: eventId, eventType, published, actor, target    → PASS
published is ISO 8601 date string → parse and format             → PASS
If FAIL: check filter syntax (Okta is strict), check date format
Tab 5: ↔ User Compare
Two inputs: User A and User B (both autocomplete, same as Tab 1).

On compare click:

// Load both users
const userA = await authenticatedFetch(`/api/v1/users/${emailA}`);
const userB = await authenticatedFetch(`/api/v1/users/${emailB}`);

// Load their groups
const groupsA = await authenticatedFetch(`/api/v1/users/${userA.id}/groups`);
const groupsB = await authenticatedFetch(`/api/v1/users/${userB.id}/groups`);
Group diff algorithm:

function computeGroupDiff(groupsA, groupsB) {
  const mapA = new Map(groupsA.map(g => [g.id, g]));
  const mapB = new Map(groupsB.map(g => [g.id, g]));
  
  const onlyA = groupsA.filter(g => !mapB.has(g.id));
  const onlyB = groupsB.filter(g => !mapA.has(g.id));
  const both  = groupsA.filter(g => mapB.has(g.id));
  
  return { onlyA, onlyB, both };
}
Rendered sections:

Comparison table:
Attribute	User A	User B
Status	status badge	status badge
Department	dept	dept
Title	title	title
Manager	name	name
MFA count	N	N
Device count	N	N
Group count	N	N
Group diff:
🟢 Only User A has (N groups): Listed with badges — these are permissions User B is missing
🔴 Only User B has (N groups): Listed with badges — these are permissions User A is missing
🟡 Both have (N groups): Collapsible list
Recommendation: "To match User B's permissions, add User A to: [group names]" and vice versa.
Checkpoint F5.1 — Compare flow:

User A loaded: id, profile, status                            → PASS
User B loaded: id, profile, status                            → PASS
Groups A loaded: 10 groups                                    → PASS
Groups B loaded: 8 groups                                     → PASS
Diff computed: onlyA(3), onlyB(1), both(7)                    → PASS
onlyA + onlyB + both = unique groups total                    → PASS
If FAIL: check diff algorithm, check group arrays are compared by ID not name
Tab 6: 📎 App Access
Two inputs: App selector (autocomplete) and User selector (autocomplete).

API calls:

// Get all apps
const apps = await authenticatedFetch('/api/v1/apps?limit=200');
// (Cache apps list, it doesn't change often)

// Get user's app links
const appLinks = await authenticatedFetch(`/api/v1/users/${userId}/appLinks`);

// Get specific app details
const app = await authenticatedFetch(`/api/v1/apps/${appId}`);
Rendered sections:

App card: Name, ID, Status, Created, Sign-on mode
Assignment type:
Direct: Check if user is in app's direct assignment list
Via groups: Which groups grant access to this app
Via group nesting: (group → subgroup → app)
Effective access: ASSIGNED / NOT_ASSIGNED / VIA_GROUP
Last used timestamp
Connection type (SAML/OIDC/SWA)
Tab 7: 🏢 Org Chart
Single user search (autocomplete).

API calls:

const user = await authenticatedFetch(`/api/v1/users/${email}`);
// Manager is typically in user.profile.manager
const manager = user.profile.manager; // email string
const managerId = user.profile.managerId; // Okta user ID

// If manager email available, load manager
const managerProfile = manager ? await authenticatedFetch(`/api/v1/users/${manager}`) : null;
Note: Okta doesn't have a native org chart API. This tab relies on Okta profile's manager attribute being populated. It's a best effort feature.

Rendered hierarchy:

User Name — Title
  │
  ├── Reports to:
  │   └── Manager Name — Manager Title
  │        └── Manager's Manager — Title
  │
  ├── Direct Reports: (N)
  │   ├── Name — Title
  │   └── Name — Title
  │
  └── Peers (same manager):
      ├── Name — Title
      └── Name — Title
Direct reports and peers can only be found by querying all users with ?filter=profile.manager eq "${email}" — this is potentially slow for large orgs. Cache the results and show loading indicator.

Checkpoint F7.1 — Manager lookup:

User profile has manager field: ___ (email or null)              → check
If manager field exists: authenticatedFetch returns manager profile → PASS
If no manager field: show "No manager listed" — not an error     → PASS
Tab 8: 📤 Export & Bulk
Bulk User Lookup:

Textarea: paste emails (one per line)
"Lookup" button → iterate through emails with authenticatedFetch
Progress: Show progress bar: 12 / 47 processed

Results table:

Email, Status, Department, Title, Manager, Groups count, MFA enrolled, Devices count
Each row color-coded by status
[Export All to CSV]
Group Membership Report:

Group selector (autocomplete)
"Generate Report" button
Returns: email, status, department, manager, enrolled, devices (per group member)
Downloads as CSV
Section G: Group Auto-Detection (Smart Filters)
G1. Built-in Patterns
const DEFAULT_PATTERNS = {
  fw:       { label: 'Firewall',     icon: '🔥' },
  firewall: { label: 'Firewall',     icon: '🔥' },
  sec:      { label: 'Security',     icon: '🛡️' },
  security: { label: 'Security',     icon: '🛡️' },
  vpn:      { label: 'VPN',          icon: '🔒' },
  network:  { label: 'Network',      icon: '🌐' },
  aws:      { label: 'AWS Access',   icon: '☁️' },
  azure:    { label: 'Azure Access', icon: '☁️' },
  mdm:      { label: 'MDM',          icon: '📱' },
  dev:      { label: 'Developer',    icon: '💻' },
  admin:    { label: 'Admin',        icon: '🎯' },
  app:      { label: 'App',          icon: '📎' },
  helpdesk: { label: 'Help Desk',    icon: '🎫' },
  noc:      { label: 'NOC',          icon: '🖥️' },
  prod:     { label: 'Production',   icon: '⚙️' },
  test:     { label: 'Test',         icon: '🧪' },
  read:     { label: 'Read Only',    icon: '👁️' },
  write:    { label: 'Read/Write',   icon: '✏️' },
};
G2. Detection Algorithm
function detectGroupCategory(groupName) {
  const lower = groupName.toLowerCase();
  for (const [pattern, category] of Object.entries(patterns)) {
    if (lower.includes(pattern) || lower.includes(pattern.replace('_', ''))) {
      return category;
    }
  }
  return { label: 'Other', icon: '📁' };
}
G3. Recent Changes Detection
Query Okta system logs for group.membership.add and group.membership.remove events for the specific user, then filter to only groups the user is currently a member of (for the "recently added" check).

async function getRecentGroupChanges(userId, userGroups, daysBack = 7) {
  const since = new Date(Date.now() - daysBack * 86400000).toISOString();
  
  const events = await authenticatedFetch(
    `/api/v1/logs?filter=actor.id eq "${userId}" and ` +
    `(eventType eq "group.user_membership.add" or eventType eq "group.user_membership.remove") ` +
    `and published ge "${since}"&limit=50`
  );
  
  const currentGroupIds = new Set(userGroups.map(g => g.id));
  const added = [];
  const removed = [];
  
  for (const event of events) {
    const groupId = extractTargetGroupId(event);
    const groupName = extractTargetGroupName(event);
    const timestamp = event.published;
    
    if (event.eventType === 'group.user_membership.add' && currentGroupIds.has(groupId)) {
      added.push({ id: groupId, name: groupName, since: timestamp, daysAgo: daysSince(timestamp) });
    }
    if (event.eventType === 'group.user_membership.remove' && !currentGroupIds.has(groupId)) {
      removed.push({ id: groupId, name: groupName, since: timestamp, daysAgo: daysSince(timestamp) });
    }
  }
  
  return { added, removed };
}
Checkpoint G3.1 — Recent changes:

authenticatedFetch('/api/v1/logs?filter=...') returns events   → PASS
Events filtered by eventType group.user_membership.add/.remove  → PASS
Added groups filtered to only those user still has              → PASS
Removed groups filtered to only those user no longer has        → PASS
If FAIL: check log filter syntax, check event target structure
Section H: Autocomplete Implementation
H1. User Autocomplete
async function searchUsers(query) {
  if (query.length < 2) return [];
  const result = await authenticatedFetch(`/api/v1/users?q=${encodeURIComponent(query)}&limit=10`);
  return result.map(u => ({
    id: u.id,
    label: `${u.profile.displayName || u.profile.login} <${u.profile.login}>`,
    value: u.profile.login,
    subtitle: u.profile.department || u.profile.title || ''
  }));
}
H2. Group Autocomplete
async function searchGroups(query) {
  if (query.length < 2) return [];
  const result = await authenticatedFetch(`/api/v1/groups?q=${encodeURIComponent(query)}&limit=10`);
  return result.map(g => ({
    id: g.id,
    label: g.profile.name,
    value: g.id,
    subtitle: g.profile.description || ''
  }));
}
H3. Debounce
function debounce(fn, ms = 300) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
const debouncedSearch = debounce(searchUsers, 300);
Section I: Hotkey System
I1. Global Hotkeys
Key	Action
Ctrl + CapsLock	Toggle panel visibility (show/hide)
Escape	Close panel (remove from DOM)
Ctrl + F	Focus the search bar
Ctrl + 1 through Ctrl + 8	Switch to tab 1-8
Ctrl + ,	Open settings
Up/Down arrows	Navigate autocomplete results
Enter	Select autocomplete result
I2. Implementation
document.addEventListener('keydown', (e) => {
  if (e.ctrlKey && e.getModifierState('CapsLock')) {
    e.preventDefault();
    togglePanelVisibility();
  }
  if (e.key === 'Escape') {
    closePanel();
  }
  if (e.ctrlKey && !e.shiftKey && !e.altKey && e.key >= '1' && e.key <= '8') {
    e.preventDefault();
    switchTab(parseInt(e.key));
  }
  // ... etc
});
Section J: Panel Management
J1. Drag
titleBar.addEventListener('mousedown', (e) => {
  isDragging = true;
  startX = e.clientX - panel.offsetLeft;
  startY = e.clientY - panel.offsetTop;
});

document.addEventListener('mousemove', (e) => {
  if (!isDragging) return;
  panel.style.left = (e.clientX - startX) + 'px';
  panel.style.top = (e.clientY - startY) + 'px';
  panel.style.right = 'auto';
});

document.addEventListener('mouseup', () => {
  isDragging = false;
  savePosition();
});
J2. Position Persistence
function savePosition() {
  localStorage.setItem('okta-toolbox-position', JSON.stringify({
    left: panel.style.left,
    top: panel.style.top
  }));
}

function loadPosition() {
  const saved = localStorage.getItem('okta-toolbox-position');
  if (saved) {
    const pos = JSON.parse(saved);
    panel.style.left = pos.left;
    panel.style.top = pos.top;
    panel.style.right = 'auto';
  }
}
J3. Toggle Visibility
function togglePanelVisibility() {
  if (panel.style.display === 'none') {
    panel.style.display = '';
    // Refocus any active content
  } else {
    panel.style.display = 'none';
  }
}
Section K: Settings Modal
Stored in localStorage:

const DEFAULT_SETTINGS = {
  theme: 'dark',
  hotkey: 'ctrl+capslock',
  panelWidth: '480px',
  panelHeight: '600px',
  resultsPerPage: 50,
  cacheDuration: 30,
  cacheEnabled: true,
  showTimestamps: 'relative', // 'relative' or 'absolute'
  startupTab: 'deepdive', // tab index to open on launch
  groupFilters: {}, // user custom patterns
  autoDetectGroups: true,
  recentChangesDays: 7,
  panelOpacity: 0.95,
};
Settings modal UI:

Toggle switches for boolean options
Dropdowns for choice options
Text inputs for custom group patterns
"Add pattern" button → name + icon + pattern text
"Reset to defaults" button
Section L: Error Handling Reference
L1. Error Types
Error Code	Meaning	User Message	Debug Action
SESSION_EXPIRED	Okta session cookie expired	"Session expired. Please refresh Okta page."	Refresh page, re-click bookmarklet
NOT_FOUND	User/group/device not found	"No results found for [query]"	Check spelling, check resource exists
RATE_LIMITED	Too many API calls	"Rate limited. Retrying..."	Wait, check x-rate-limit-remaining headers
NETWORK_ERROR	Browser offline or fetch failed	"Network error. Check connection."	Check browser connectivity, check Okta is reachable
NOT_IN_IFRAME	Script not running inside iframe	"Not loaded correctly. Re-click bookmarklet."	Remove existing iframe, click bookmarklet again
PARSE_ERROR	API returned non-JSON	"Unexpected response from Okta."	Check browser console for response body
CSP_BLOCKED	iframe blocked by CSP	"Browser blocked the panel. Trying alternate method..."	Auto-fallback to script injection method
TIMEOUT	Request took > 15s	"Request timed out. Try again."	Check Okta server load, check network latency
L2. Diagnostic Mode
The UI should have a "debug mode" toggle (hidden behind triple-click on the version number in the footer). When enabled:

Shows raw JSON responses from each API call
Shows timing per API call
Shows rate limit headers
Shows cache hit/miss status
Shows error stack traces in a floating console
Section M: Bookmarks Tab (FROM ORIGINAL DOCK)
The PowerShell dock we discussed earlier is a separate project. This spec covers only the Okta Toolbox bookmarklet. The PowerShell dock will be documented separately.

Section N: Security & Detectability Notes
No files written to disk — everything lives in browser memory
No network calls outside Okta origin — all fetch calls go to same origin as parent page
No API tokens — reuses browser session cookies only
No data exfiltration — no outbound requests, no analytics, no phone-home
localStorage only — for settings and cache, same-origin isolated
Section O: Implementation Order (Phased)
Phase 1: Bootstrap & UI Shell
Create okta-toolbox.html with full HTML structure
Implement CSS theme (dark, Apple-like)
Implement iframe injection bookmarklet
Test: Bookmarklet creates visible iframe on Okta page
Phase 2: API Client + Auth
Implement authenticatedFetch(url)
Implement error handling (401, 404, 429, network)
Implement caching layer
Test: API calls return data, errors display correctly
Phase 3: Tab 1 (User Deep Dive)
Implement autocomplete search
Implement user card rendering
Implement group list with badges
Implement MFA and device sections
Test: Search user → see full card
Phase 4: Tab 5 (User Compare)
Implement two-user search
Implement group diff algorithm
Implement comparison table rendering
Test: Compare two users → see diff
Phase 5: Tab 2 (Group Explorer)
Implement group search
Implement member list with pagination
Implement nesting display
Group filtering in-page
Test: Browse group → see members
Phase 6: Tabs 3, 4 (MFA/Devices, Events)
MFA factor display
Device compliance display
Event log query + table
Test: All tabs load correct data
Phase 7: Tabs 6, 7, 8 (App Access, Org Chart, Bulk)
App access lookup
Org chart (best effort)
Bulk lookup + progress
CSV export
Phase 8: Polish
Hotkeys
Settings modal
Auto-detect group filters
Animations and transitions
Debug mode
Error toasts
Section P: Testing Checklist (Debug with AI)
When the AI gets stuck, check these in order:

P1. If iframe doesn't appear:
[ ] F12 Console shows no errors
[ ] Bookmarklet URL is pasted correctly (not truncated)
[ ] Browser CSP allows data: URIs (test: document.createElement('iframe').src='data:text/html,<h1>test</h1>')
[ ] If CSP blocked, switch to script injection method
P2. If iframe appears but is blank:
[ ] data: URI contains full HTML (check in Elements panel)
[ ] HTML string is properly encoded (encodeURIComponent)
[ ] No syntax errors in HTML (check Console)
P3. If API calls fail:
[ ] parent.fetch() works (test in Console: await parent.fetch('/api/v1/users/me').then(r => r.json()))
[ ] User is logged into Okta (test: parent.fetch returns 200 not 401)
[ ] Endpoint path is correct (start with /api/v1/...)
[ ] If 404: check URL, check resource exists
[ ] If 429: wait 30s, retry
[ ] If CORS error: check parent.location.origin matches fetch URL origin
P4. If autocomplete doesn't work:
[ ] API returns results for query (test in Console)
[ ] Autocomplete dropdown renders (check DOM)
[ ] Debounce timing is correct (300ms default)
[ ] Click handler fires (check Console log)
P5. If group diff is wrong:
[ ] Both users have groups loaded (compare arrays in Console)
[ ] Diff compares by group.id not group.name (names can differ, IDs don't)
[ ] onlyA + onlyB + both = total unique groups
P6. If events don't load:
[ ] Filter syntax is valid Okta SCIM filter
[ ] User has events in selected time range
[ ] Pagination cursor handled correctly
P7. If data: URI is too large:
[ ] Bookmarklet truncates pasted text (browser limit ~2MB for data: URIs, we'll be ~50KB so fine)
[ ] If still too large: compress HTML (remove whitespace, shorten CSS class names)
Section Q: Bookmarklet Code
The actual bookmarklet that users save as a bookmark:

javascript:(function(){if(document.getElementById('okta-toolbox-frame'))return;var h='[BASE64_OR_ENCODED_HTML]';var f=document.createElement('iframe');f.id='okta-toolbox-frame';f.style.cssText='position:fixed;top:80px;right:20px;width:480px;height:600px;border:none;z-index:999999;border-radius:12px;box-shadow:0 8px 32px rgba(0,0,0,.5);background:#1c1c1e;';f.src='data:text/html;charset=utf-8,'+encodeURIComponent(h);document.body.appendChild(f);})();
The AI must generate the [BASE64_OR_ENCODED_HTML] by minifying the full okta-toolbox.html into a single line and URL-encoding it.

Alternative (if CSP blocks data: URIs):

javascript:(function(){if(document.getElementById('okta-toolbox-container'))return;var c=document.createElement('div');c.id='okta-toolbox-container';c.innerHTML='[FULL_HTML_ESCAPED]';document.body.appendChild(c);var s=document.createElement('script');s.textContent='[FULL_JS]';document.body.appendChild(s);})();
This injects the HTML directly into the page DOM (not iframe). The HTML div uses position:fixed like the iframe. The script is injected separately and initializes the app on the div's children.