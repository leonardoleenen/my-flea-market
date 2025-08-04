# Product Card Specification for Product List Page (PLP)

## Overview

The product card is the fundamental building block of any successful eCommerce PLP. It must balance information density with visual clarity to drive both discovery and conversion.

## Core Components

### 1. Product Image

**Primary Requirements:**

- High-quality product photography as the hero element
- 1:1 aspect ratio for grid consistency
- Support for multiple images on hover/interaction
- Fast loading with progressive enhancement

**Visual Indicators:**

- Discount badge (e.g., "-25%") positioned top-left or top-right
- "NEW" badge for recent arrivals
- "LIMITED" or "LOW STOCK" urgency indicators
- "BESTSELLER" for social proof

### 2. Product Information Hierarchy

#### Primary Information (Always Visible)

1. **Product Name**
   - Brand name (if multi-brand store)
   - Product title (concise, 2-line maximum)
   - Key variant info (e.g., "3-Pack" or "Large")

2. **Pricing Display**
   - **Current Price**: Prominent, largest font size
   - **Original Price**: Strikethrough, smaller, grayed out
   - **Discount Percentage**: Eye-catching color (red/orange)
   - **Price per Unit**: When applicable (e.g., "$2.50/oz")

3. **Availability Status**
   - Clear stock indicators
   - Estimated delivery timeframe
   - Pre-order status when applicable

#### Secondary Information (Revealed on Hover/Tap)

- Color/size variants available
- Customer rating (stars + review count)
- Quick add to cart functionality
- Save to wishlist option
- Quick view modal trigger

### 3. Discount Display Strategy

**Discount Hierarchy:**

1. **Percentage Badge**: Most prominent (e.g., "-40%")
2. **Savings Amount**: "Save $25.00"
3. **Price Comparison**: Was/Now pricing
4. **Bundle Savings**: "Buy 2 Save 20%"

**Discount Types to Support:**

- Percentage off
- Fixed amount off
- BOGO (Buy One Get One)
- Bundle deals
- Member/loyalty pricing
- Time-limited offers

**Visual Treatment:**

- Red/warm colors for urgency
- Consistent badge styling
- Clear original vs. discounted price
- Countdown timers for flash sales

## Behavioral Specifications

### Desktop Interaction

- **Hover State**: Elevate card, show secondary image, reveal quick actions
- **Click Behavior**: Navigate to PDP
- **Quick Actions**: Add to cart, wishlist, compare

### Mobile Interaction

- **Tap**: Show quick actions overlay
- **Swipe**: Browse product images
- **Long Press**: Quick preview

## Trust & Urgency Elements

### Social Proof

- Star ratings (when 4+ stars)
- Review count
- "X people viewing"
- "Y sold in last 24 hours"

### Urgency Indicators

- Stock levels ("Only 3 left")
- Deal expiration
- Limited-time pricing
- Shipping cutoff times

## Performance Considerations

### Loading Strategy

- Skeleton screens while loading
- Image lazy loading
- Prioritize above-fold content
- Optimize for Core Web Vitals

### Image Optimization

- Multiple resolutions for different devices
- WebP format with fallbacks
- Blur-up technique for perceived performance

## Accessibility Requirements

### WCAG 2.1 AA Compliance

- Sufficient color contrast (4.5:1 minimum)
- Focus indicators for keyboard navigation
- Screen reader announcements for prices
- Alt text for all images
- ARIA labels for interactive elements

### Inclusive Design

- Touch targets minimum 44x44px
- Clear visual hierarchy
- No information conveyed by color alone
- Consistent interaction patterns

## Responsive Behavior

### Mobile (320px - 768px)

- Simplified information display
- Larger touch targets
- Stack price information vertically
- Hide secondary information

### Tablet (768px - 1024px)

- Balanced information density
- Show ratings inline
- Maintain aspect ratios

### Desktop (1024px+)

- Full information display
- Hover interactions enabled
- Quick action buttons

## Content Guidelines

### Product Names

- Lead with brand (if applicable)
- Focus on key differentiators
- Avoid redundant words
- Use consistent formatting

### Price Display

- Always show currency
- Use proper decimal places
- Group thousands with commas
- Show tax-inclusive pricing (market dependent)

### Discount Communication

- Be transparent about savings
- Show calculation basis clearly
- Avoid misleading comparisons
- Honor advertised prices

# Product Card Development - Team Handoff PRP

## Phase 1: eCommerce Expert → Designer

### Your Mission as eCommerce Expert

You are responsible for communicating the business needs and customer insights that will shape the product card design. Your handoff to the Designer must be clear, data-driven, and focused on conversion.

### What You Must Deliver to Designer

#### 1. Business Objectives

- **Primary Goal**: What specific action should the card drive? (e.g., "Increase click-through to product pages by 20%")
- **Target Metrics**: Define success (CTR, add-to-cart rate, conversion rate)
- **Customer Problems**: What shopping pain points must the card solve?

#### 2. Customer Insights Package

- **Shopping Behavior Data**: How customers currently interact with product cards
- **Decision Factors**: Ranked list of what drives purchase decisions (price, reviews, shipping, etc.)
- **Friction Points**: Where customers abandon or get confused
- **Device Usage**: Mobile vs. desktop shopping patterns

#### 3. Pricing & Discount Requirements

```
Must Display:
- Regular price (always)
- Sale price (when applicable)
- Percentage saved (for discounts >10%)
- Member price (for logged-in members)
- Bundle savings (when part of offer)
- Price per unit (for consumables)

Business Rules:
- Show original price with strikethrough during sales
- Display "Member Exclusive" for member-only pricing
- Highlight savings amount when >$10
- Show installment options for items >$100
```

#### 4. Inventory & Urgency Rules

- When to show "Low Stock" (e.g., <5 items)
- When to display "Selling Fast" (e.g., >10 sold in last hour)
- How to indicate pre-orders or backorders
- Shipping cutoff time displays

#### 5. Trust & Social Proof Elements

- Minimum rating to display (e.g., only show if 4+ stars)
- Review count thresholds
- Bestseller badge criteria
- New arrival timeframe
- Verified purchase indicators

### Key Questions Designer Should Ask You

1. What's the single most important element on the card?
2. Which customer segments are we optimizing for?
3. What's our mobile vs. desktop revenue split?
4. Are there seasonal considerations?
5. What's working/not working with current cards?

## Phase 2: Designer → Frontend Developer

### Your Mission as Designer

Transform business requirements into a visually compelling, user-friendly product card design. Your handoff to Frontend must be pixel-perfect, with every interaction and edge case considered.

### What You Must Deliver to Frontend

#### 1. Design System Foundation

```
Card Anatomy:
┌─────────────────────┐
│ [Badge]   [Wishlist]│ ← Badge Layer
│                     │
│    Product Image    │ ← Image Container
│                     │
├─────────────────────┤
│ Brand Name          │ ← Content Area
│ Product Title       │
│ ★★★★★ (128)        │
│ $49.99  $89.99 -44%│
│ [Add to Cart]       │
└─────────────────────┘
```

#### 2. Complete State Designs

**Interactive States:**

- Default (desktop & mobile)
- Hover (desktop only)
- Active/Pressed
- Focus (keyboard navigation)
- Loading (skeleton)
- Error (image failed)
- Disabled (out of stock)

**Content Variants:**

- Regular price only
- With discount
- With member price
- Bundle pricing
- Pre-order state
- Coming soon
- Sold out

#### 3. Responsive Specifications

**Breakpoint Behaviors:**

```
Mobile (320-767px):
- 2 cards per row
- Simplified information
- Tap to reveal actions
- Stack prices vertically

Tablet (768-1023px):
- 3 cards per row
- Show ratings inline
- Hover states begin

Desktop (1024px+):
- 4 cards per row
- Full hover effects
- All information visible
```

#### 4. Interaction Specifications

**Desktop Hover Sequence:**

1. Mouse enter: Card elevates, shadow deepens
2. Image: Slight zoom (scale 1.05)
3. Quick actions: Fade in
4. Mouse leave: Smooth return to default

**Mobile Touch:**

1. Touch start: Slight scale down (0.98)
2. Touch end: Return to normal
3. Long press: Show quick actions

#### 6. Accessibility Annotations

- Focus order for keyboard navigation
- Color contrast ratios (must pass WCAG AA)
- Screen reader labels for all interactive elements
- Alt text patterns for images

#### 7. Edge Cases & Error Handling

- Very long product names (truncation rules)
- Missing product images (placeholder design)
- Multiple badges (stacking order)
- Price display for very large numbers
- No reviews state
- Network error states
