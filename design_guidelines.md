# KumbhConnect Design Guidelines

## Design Approach
**Selected System:** Material Design 3 with cultural sensitivity adaptations
**Rationale:** Utility-focused pilgrim assistance app requiring maximum clarity, accessibility, and offline reliability. Material Design provides robust mobile patterns while allowing cultural customization for the Kumbh Mela context.

## Core Design Principles
1. **Clarity Over Aesthetics** - Information hierarchy must be instantly scannable
2. **Cultural Reverence** - Respectful visual language appropriate for spiritual context
3. **Touch-First** - All interactions optimized for varied dexterity levels
4. **Offline Resilience** - Clear visual indicators for data freshness and connectivity

---

## Typography

**Font Family:** Noto Sans (via Google Fonts CDN) - Excellent multi-language support including Devanagari
- Primary: Noto Sans (Latin/English)
- Secondary: Noto Sans Devanagari (Hindi/regional languages)

**Type Scale:**
- Display: 32px/700 weight (screen titles)
- Headline: 24px/600 weight (section headers)
- Body Large: 18px/400 weight (primary content)
- Body: 16px/400 weight (secondary content)
- Caption: 14px/400 weight (timestamps, metadata)
- Button Text: 16px/600 weight (all CTAs)

**Line Height:** 1.5 for body text, 1.3 for headings

---

## Layout System

**Spacing Units:** Tailwind scale of **4, 8, 12, 16, 24** (p-1 through p-6)
- Screen padding: p-4 (16px horizontal margins)
- Component spacing: gap-4, space-y-4
- Section separation: mb-6 or mb-8
- Button padding: px-6 py-3

**Grid Structure:**
- Single column layout (mobile-first)
- Cards: Full width minus screen padding
- Bottom nav: Fixed height h-16 (64px)
- Safe area: pb-20 on scrollable content (accounts for bottom nav)

**Container Constraints:**
- Max width: 480px (centered for tablet/desktop)
- Min touch target: 44px × 44px (wcag compliant)

---

## Component Library

### Bottom Navigation (Primary)
- Fixed position at bottom
- 4-5 icon + label tabs
- Icons: Material Icons via CDN (outlined style)
- Active state: Icon filled variant + label weight 600
- Height: 64px, icon size 24px, label 12px
- Background: Solid surface with subtle top border

### Cards
- Rounded corners: rounded-lg (8px)
- Elevation: Subtle shadow (shadow-md)
- Padding: p-4
- Stack vertically with gap-3
- Include icon + title + description pattern
- Status badges where relevant (Live, Offline, Updated 2h ago)

### Buttons
- Primary CTA: Large rounded-full buttons (px-8 py-4)
- Secondary: Outlined variant with border-2
- Icon buttons: 48px × 48px circular for key actions
- Disabled state: Reduced opacity (opacity-50)

### AI Chat Interface
- Chat bubble design: Rounded-2xl with tail
- User messages: Align right
- AI responses: Align left with bot avatar icon
- Input: Fixed bottom bar above tab nav (h-14)
- Typing indicator: Animated dots

### Data Lists
- List items: py-3 with border-b divider
- Left icon (24px) + title + subtitle layout
- Right metadata (time/status)
- Swipe actions not included (keep simple)

### Offline Indicators
- Top banner: Warning-colored strip (h-10) when offline
- Icon: Cloud-off from Material Icons
- Text: "Offline - Showing cached data"
- Dismissible but persistent until online

### Language Selector
- Floating action button (bottom-right, above nav)
- Opens modal overlay with language grid
- Flags + language names in native script

---

## Interaction Patterns

**Screen Transitions:** Instant state switch (no animations for hackathon speed)

**Loading States:** 
- Skeleton screens for data-heavy screens
- Spinner only for AI responses

**Error States:**
- Inline error messages below inputs
- Full-screen empty states with icon + message + retry button

**Scrolling:**
- Smooth native scroll
- Infinite scroll disabled (show "Load more" buttons)

---

## Images

**Hero Images:** NOT used (utility app prioritizes information density)

**Icon Usage:**
- Material Icons throughout via CDN
- Tab bar: Outlined when inactive, Filled when active
- Screen headers: 40px feature icons (e.g., map pin, calendar, chat)
- Empty states: 120px illustrative icons

**Image Placement:**
- Location cards: Small thumbnail (64px × 64px) on left
- Event listings: Optional 16:9 banner images (if available in data)
- Chat avatars: 32px circular bot icon

---

## Accessibility Requirements

- Minimum text size: 16px (never smaller)
- Color contrast: AAA standard for all text
- Touch targets: Minimum 44px
- Focus indicators: 2px visible outline on keyboard nav
- Screen reader labels on all interactive elements
- Semantic HTML throughout (nav, main, article, etc.)

---

## Data Presentation

**Timestamps:** 
- Format: "Updated 2 hours ago" (relative)
- Placement: Top-right of cards, bottom of screens

**Missing Data:**
- Show placeholder text: "Information not available"
- Never hide UI elements, just disable/gray out

**Offline Cache Indicator:**
- Small cloud-download icon + "Cached" label on data cards

---

## Cultural Considerations

- Avoid red/green combinations (cultural sensitivities)
- Use saffron/orange and blue as accent options (culturally appropriate)
- Include prayer/namaste icons where relevant
- Respectful imagery - no decorative religious symbols