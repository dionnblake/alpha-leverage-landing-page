# Alpha Leverage Website Redesign — Session Handoff

**Date:** 2026-08-23  
**Status:** Ready for New Session — Design Planning Complete, Build Phase Next

---

## What Was Accomplished This Session

### 1. Explored Existing Site
- **Location:** `C:\Users\ALPHA\Desktop\VIBE CODING PROJECTS\Alpha Leverage website landing page`
- **Current live site:** https://alphaleverage.alphastartsnow.com/
- **Current tech stack:** HTML5, CSS3, GSAP (ScrollTrigger), GHL integration
- **Current structure:**
  - Navigation (Meet Amanda, ROI Calculator, Pricing, FAQ, Get Started)
  - Hero section with CTA buttons ("Speak to Amanda", "Text with Amanda")
  - Use case cards (Owner On Jobsite, After-Hours Demand, Overloaded Office)
  - Demo section (The Miss → The Catch → The Close)
  - ROI Calculator
  - Pricing section
  - FAQ section
  - Contact/Callback form

### 2. Reviewed Voice Agent Setup
- **Agent name:** Amanda (internally called Clara in knowledgebase)
- **Platform:** GHL (Go High Level)
- **Integration:** `window.openGhlChatFromCTA()` for voice/chat
- **Pricing model:**
  - Voice agent only: $297/month
  - Text agent only: $297/month
  - Voice + text: $397/month
  - Setup fee: $397

### 3. User Vision Clarified
- **Goal:** Create a BRAND NEW site that's:
  - ✅ More professional & premium looking
  - ✅ Interactive and lively (animations throughout)
  - ✅ Modern design from scratch
  - ✅ Keeps all existing sections (use cases, demo, pricing, FAQ, contact)
  - ✅ Preserves Amanda/GHL voice agent functionality

### 4. Also Built (Previous Session)
- **Scroll-craft rebuild** ("The Leak" narrative for plumbers) — 15 tasks completed, 11 commits
- **Location:** `C:\Users\ALPHA\Desktop\VIBE CODING PROJECTS\ALPHA LEVERAGE REBUILD 8222026\scroll-craft`
- **Status:** Fully functional, live on `http://localhost:8000`
- **Note:** This was a different approach (single-page scroll narrative) — user prefers the NEW site rebuild of the original site structure

---

## What Needs to Happen Next

### Phase 1: Design & Build New Site (Priority)
**Goal:** Create a modern, premium, animated version of the current site

**Tasks:**
1. **New index.html** — Modern semantic HTML with all existing sections:
   - Navigation (updated design)
   - Hero (modern CTA flow to Amanda)
   - Use case cards (animated on scroll)
   - Demo section (enhanced interactive feel)
   - ROI Calculator (interactive)
   - Pricing cards (animated)
   - FAQ (accordion with animations)
   - Contact form (modern, validated)

2. **Premium CSS** — Modern design system:
   - Modern color palette (professional, not the current mesh bg)
   - Typography refresh (keep Outfit + JetBrains Mono or upgrade)
   - Spacing & layout (grid/flexbox)
   - Animation utilities (fade-in, slide-in, scale, etc.)
   - Dark/light mode support (optional but nice)
   - Responsive breakpoints (mobile-first)

3. **JavaScript with Animations** — Make it ALIVE:
   - Scroll-driven animations (elements animate as you scroll)
   - Hover interactions (cards lift, buttons scale, etc.)
   - Section reveals (staggered entry animations)
   - Parallax effects (optional depth layers)
   - Smooth transitions throughout
   - GSAP or vanilla JS (your choice)

4. **Amanda Integration** — Preserve voice agent:
   - Keep GHL voice chat button (prominent but not intrusive)
   - Text chat option
   - Callback fallback
   - Make buttons part of the modern design aesthetic

5. **Responsive & Testing:**
   - Mobile-first design (plumbers check on jobsites)
   - Test on desktop, tablet, mobile
   - Cross-browser verify (Chrome, Firefox, Safari, Edge)
   - Performance optimize (animations smooth 60fps)

---

## Key Files & Decisions

### Current Site Structure
- `index.html` — Main page (current live version)
- `style.css` — Styling
- `index_old.html` — Archive
- Images: `hero.png`, `box1.png`, `box2.png`, `box3.png`, `growth.png`

### Project Context
- **Git branch:** master (up to date with origin)
- **Deployment:** Hostinger (has backup zips available)
- **No breaking changes allowed** — Amanda/GHL integration must remain

### Design Guidance
- Keep it professional (B2B SaaS, not flashy)
- Animations should enhance UX, not distract
- Modern = clean, generous whitespace, good typography
- Interactive = responsive, smooth transitions, engaging but not over-engineered
- Plumber audience = straightforward messaging, clear value

---

## Next Session Action Items

1. **Create new modern index.html** with all sections
2. **Write modern CSS** with animation utilities
3. **Add JavaScript** for scroll-triggered animations & interactivity
4. **Test locally** (start HTTP server on port 8000 or 8080)
5. **Verify Amanda integration** works with new design
6. **Responsive test** (desktop, tablet, mobile)
7. **Deploy to live site** when ready

---

## Quick Reference

- **Original site folder:** `C:\Users\ALPHA\Desktop\VIBE CODING PROJECTS\Alpha Leverage website landing page`
- **Scroll-craft rebuild (archive):** `C:\Users\ALPHA\Desktop\VIBE CODING PROJECTS\ALPHA LEVERAGE REBUILD 8222026\scroll-craft`
- **Live site:** https://alphaleverage.alphastartsnow.com/
- **Amanda/GHL function:** `window.openGhlChatFromCTA()`
- **Local test:** `python -m http.server 8000 --directory .`

---

## Notes for Next Agent

This is a straightforward redesign project:
- User wants a **completely fresh, modern design**
- Keep all **existing functionality & sections**
- Add **smooth animations throughout**
- Preserve **Amanda/GHL voice agent integration**
- Target: **Professional, interactive, lively feel**

No blockers. Ready to build. Start with HTML structure, then CSS design system, then JavaScript animations.

**Owner:** Blake (@illproducers@gmail.com)  
**Project:** Alpha Leverage — New Modern Website Redesign
