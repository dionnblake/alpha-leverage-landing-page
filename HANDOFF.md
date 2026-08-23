# HANDOFF — Alpha Leverage Website Redesign

**Date:** August 23, 2026  
**Status:** Ready for Build Phase

---

## Project Overview

**Goal:** Create a brand new, modern, professional, interactive website for Alpha Leverage that:
- Looks premium and polished
- Features smooth animations throughout (scroll-driven, hover effects, transitions)
- Integrates Amanda (GHL voice agent) for lead capture
- Maintains all existing sections (use cases, demo, pricing, FAQ, contact)
- Is fully responsive for mobile (jobsite plumbers)
- Feels "alive" with engaging interactions

**User Request:** Build a better site that's more professional, interactive, and overall better looking.

---

## Current Site Analysis

**Location:** `C:\Users\ALPHA\Desktop\VIBE CODING PROJECTS\Alpha Leverage website landing page`

**Current Architecture:**
- index.html — Live site with Amanda (GHL) integration
- style.css — Styling
- Voice agent knowledge base: alpha-leverage-agent-knowledgebase.md
- Uses GSAP (ScrollTrigger), Outfit + JetBrains Mono fonts

**Current Sections:**
1. Hero with CTA buttons ("Speak to Amanda", "Text with Amanda")
2. Use Cases (3 cards: Owner On Jobsite, After-Hours, Overloaded Office)
3. Demo Section (Speak to Amanda with visual walkthrough)
4. ROI Calculator
5. Pricing ($297-$397/month)
6. FAQ
7. Contact Section

**Amanda/GHL Integration:**
- Voice chat: `window.openGhlChatFromCTA()`
- Text chat integration
- Qualification flow for plumbing businesses

---

## Design Brief

### Visual Requirements
- Modern, premium aesthetic (not dated)
- Clean typography hierarchy
- Professional color palette
- Generous spacing and visual breathing room
- Premium feel throughout

### Animation Requirements
✅ Scroll-driven animations (fade-in, slide-in as sections enter)  
✅ Smooth hover effects on cards/buttons  
✅ Page load animations  
✅ Parallax or depth effects (subtle)  
✅ Smooth transitions between states  

### Must-Have Sections
1. Hero — Bold CTA to speak with Amanda
2. Use Cases — 3 animated problem/solution cards
3. Demo — Interactive showcase of Amanda
4. ROI Calculator — Interactive value calculator
5. Pricing — Clear pricing display
6. FAQ — Common questions
7. Contact — Final CTA

---

## Implementation Plan

### Phase 1: Build (NEXT)
- [ ] Create new index.html with modern structure
- [ ] Build style.css with premium design + animations
- [ ] Create script.js for scroll interactions
- [ ] Integrate Amanda/GHL (voice and chat)
- [ ] Test all sections

### Phase 2: Polish
- [ ] Mobile responsiveness (390px, 768px, 1280px)
- [ ] Cross-browser testing
- [ ] Performance optimization
- [ ] Accessibility audit

### Phase 3: Deploy
- [ ] Backup current site
- [ ] Deploy new version
- [ ] Test live at alphastartsnow.com

---

## Amanda/GHL Integration Details

**Agent Name:** Amanda (externally), Clara (internally)  
**Purpose:** Qualify plumbing businesses, capture leads  
**Pricing:** $297 voice | $297 text | $397 both  
**Integration:** Window function for opening chat

**CTA Buttons Needed:**
- Hero: "Speak to Amanda" + "Text with Amanda"
- Demo: "Try Amanda Now"
- Contact: "Book Demo" / "Get Started"

---

## Success Criteria

✅ Modern, professional design  
✅ Smooth animations throughout  
✅ Amanda/GHL working perfectly  
✅ All sections present + styled  
✅ Mobile responsive  
✅ Fast loading  
✅ Accessible (WCAG AA)

---

## Reference Notes

- Current site uploaded to git in this folder
- Scroll-craft project (separate folder) has animation patterns to reference
- Follow CLAUDE.md project guidelines
- Keep Amanda integration as top priority

---

**Ready to build. All context available. 🚀**
