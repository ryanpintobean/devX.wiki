# Business Requirements Document (BRD)
## AEM Component: Promo Card

**Document Version:** 1.0  
**Created Date:** February 9, 2026  
**Author:** Ryan Pinto  
**Status:** Draft  
**Last Updated:** February 9, 2026

---

## 1. Executive Summary

The **Promo Card Component** is a versatile AEM CMS component designed to promote products and services in an engaging and visually appealing format. This component enables marketing teams and content managers to create attractive promotional cards that drive customer engagement, increase product awareness, and boost conversion rates across the website and marketing campaigns. The Promo Card supports rich media, dynamic pricing, promotional offers, and seamless call-to-action elements.

**Key Value Propositions:**
- Drive product and service visibility
- Increase conversion rates through compelling visual promotion
- Flexible promotional messaging and offers
- Enhanced customer engagement and sales
- Reusable component for campaign efficiency

---

## 2. Component Overview

| Attribute | Value |
|-----------|-------|
| **Component Name** | Promo Card |
| **Component Group** | Marketing/Commerce |
| **Primary Purpose** | Promote products and services |
| **Target Audience** | Website visitors, potential customers, existing customers |
| **AEM Version(s)** | Cloud Service |
| **Delivery Format** | Responsive, grid-compatible |
| **Integration Scope** | Product catalog, pricing engine, commerce platforms |

---

## 3. Business Objectives

- **BO1:** Enable marketing teams to create and publish promotional cards without technical assistance
- **BO2:** Increase product and service visibility across the website and digital channels
- **BO3:** Drive customer engagement and click-through rates on promotional content
- **BO4:** Support A/B testing and promotional campaigns with flexible offer configurations
- **BO5:** Improve conversion rates by showcasing products and services compellingly
- **BO6:** Provide analytics on card engagement, clicks, and conversion impact

---

## 4. Functional Requirements

### 4.1 Core Functionality

| Requirement ID | Description | Priority |
|---|---|---|
| **FR1.1** | Display product/service image with customizable dimensions | HIGH |
| **FR1.2** | Support product/service title and description fields | HIGH |
| **FR1.3** | Display product pricing (regular price and sale price) | HIGH |
| **FR1.4** | Include primary call-to-action (CTA) button with configurable text and link | HIGH |
| **FR1.5** | Support secondary CTA button (e.g., "Learn More", "View Details") | MEDIUM |
| **FR1.6** | Display promotional badge (e.g., "Sale", "New", "Limited Time") | MEDIUM |

### 4.2 Media & Content

| Requirement ID | Description | Priority |
|---|---|---|
| **FR2.1** | Support multiple image formats (JPG, PNG, WebP) | HIGH |
| **FR2.2** | Enable image alt text for accessibility | HIGH |
| **FR2.3** | Support video thumbnail or background video option | MEDIUM |
| **FR2.4** | Allow rich text description with limited HTML | MEDIUM |
| **FR2.5** | Support featured icon or category badge | LOW |

### 4.3 Pricing & Offers

| Requirement ID | Description | Priority |
|---|---|---|
| **FR3.1** | Display regular price and sale/discounted price | HIGH |
| **FR3.2** | Support percentage or fixed amount discount display | MEDIUM |
| **FR3.3** | Support promotional offer messaging (e.g., "Buy 2, Get 1 Free") | MEDIUM |
| **FR3.4** | Display stock/availability status (In Stock, Limited, Out of Stock) | MEDIUM |
| **FR3.5** | Support dynamic pricing integration with commerce backend | LOW |

### 4.4 Targeting & Scheduling

| Requirement ID | Description | Priority |
|---|---|---|
| **FR4.1** | Support scheduled start and end dates for promotions | HIGH |
| **FR4.2** | Enable audience targeting (new customers, returning customers, all users) | MEDIUM |
| **FR4.3** | Support geographic targeting (country, region) | LOW |
| **FR4.4** | Allow device-specific visibility (mobile, desktop, tablet) | MEDIUM |

### 4.5 Customization & Styling

| Requirement ID | Description | Priority |
|---|---|---|
| **FR5.1** | Support card layout variations (vertical, horizontal, minimal) | MEDIUM |
| **FR5.2** | Allow background color and text color customization | MEDIUM |
| **FR5.3** | Support custom CSS classes for theme variations | MEDIUM |
| **FR5.4** | Enable border and shadow customization | LOW |

---

## 5. Non-Functional Requirements

| Requirement ID | Description | Priority |
|---|---|---|
| **NFR1** | Component must load in < 600ms on 3G network | HIGH |
| **NFR2** | Support WCAG 2.1 Level AA accessibility standards | HIGH |
| **NFR3** | Compatible with all modern browsers (Chrome, Firefox, Safari, Edge) | HIGH |
| **NFR4** | Support AEM responsive components and grid layout | HIGH |
| **NFR5** | Include analytics tracking for impressions, clicks, and conversions | HIGH |
| **NFR6** | Implement XSS protection and input validation | HIGH |
| **NFR7** | Support multi-language content (i18n) | MEDIUM |
| **NFR8** | Optimize images with lazy loading and responsive sizing | HIGH |
| **NFR9** | Mobile-first design approach | HIGH |
| **NFR10** | SEO-friendly markup (structured data, semantic HTML) | MEDIUM |

---

## 6. Configurable Properties

### Component Dialog Configuration

| Property | Type | Default | Description | Required |
|----------|------|---------|-------------|----------|
| **Product/Service Title** | Text | - | Card title/heading | Yes |
| **Description** | RTE | - | Short product/service description | Yes |
| **Image** | Image | - | Product/service primary image | Yes |
| **Image Alt Text** | Text | - | Accessibility alt text for image | Yes |
| **Regular Price** | Number | - | Original/regular price | Yes |
| **Sale Price** | Number | - | Discounted/promotional price | No |
| **Price Currency** | Select | USD | Currency symbol (USD, EUR, GBP, etc.) | No |
| **Discount Label** | Text | - | Discount percentage or savings text (e.g., "30% OFF") | No |
| **Availability Status** | Select | In Stock | In Stock, Limited Stock, Out of Stock, Pre-order | No |
| **Promotional Badge** | Select | None | None, Sale, New, Limited Time, Popular, Featured | No |
| **Primary CTA Text** | Text | "Add to Cart" | Primary button label | No |
| **Primary CTA Link** | Path | - | Primary button link destination | Yes |
| **Primary CTA Target** | Select | Same Window | Same Window or New Window | No |
| **Secondary CTA Text** | Text | - | Secondary button label (optional) | No |
| **Secondary CTA Link** | Path | - | Secondary button link destination | No |
| **Card Layout** | Select | Vertical | Vertical, Horizontal, Minimal | No |
| **Display Rating** | Checkbox | Unchecked | Show product rating (if available) | No |
| **Rating Value** | Number | 0 | Star rating 0-5 | No |
| **Review Count** | Number | 0 | Number of reviews | No |
| **Category/Tag** | Text | - | Product category or tag | No |
| **Start Date** | DateTime | - | Scheduled promotion start date/time | No |
| **End Date** | DateTime | - | Scheduled promotion end date/time | No |
| **Audience Targeting** | Select | All Users | All Users, New Customers, Returning Customers | No |
| **Device Targeting** | CheckboxGroup | All | Mobile, Tablet, Desktop (select multiple) | No |
| **Background Color** | Color | Theme | Custom card background color | No |
| **Text Color** | Color | Theme | Custom text color | No |
| **CTA Button Color** | Color | Theme | Custom CTA button color | No |
| **Badge Color** | Color | Auto | Custom badge background color | No |
| **Custom CSS Classes** | Text | - | Additional CSS class names | No |
| **Analytics Tracking ID** | Text | - | Custom tracking identifier | No |

---

## 7. Use Cases

### UC1: Product Launch Promotion
**Actor:** Marketing Manager  
**Scenario:** Promote a newly launched product with special introductory pricing  
**Steps:**
1. Marketing manager creates a Promo Card
2. Uploads product image and sets title "New Premium Offering"
3. Configures introductory price (lower than standard)
4. Adds "New" promotional badge
5. Sets primary CTA to "Explore Now" linking to product page
6. Schedules for 2-week promotional period
7. Targets all users, especially new customers

### UC2: Seasonal Sale Campaign
**Actor:** E-commerce Manager  
**Scenario:** Promote seasonal sale with multiple product cards  
**Steps:**
1. Creates Promo Card for seasonal item
2. Sets regular and sale price with "50% OFF" discount label
3. Applies "Sale" badge
4. Adds product rating if available
5. Primary CTA: "Shop Now" → product listing
6. Sets availability as "Limited Stock" to drive urgency
7. Schedules for specific sale dates

### UC3: Cross-sell/Upsell Recommendation
**Actor:** Content Manager  
**Scenario:** Recommend complementary product to customers  
**Steps:**
1. Creates horizontal layout Promo Card
2. Configures related/complementary product details
3. Displays regular pricing
4. Primary CTA: "Add to Order" → checkout
5. Secondary CTA: "View Details" → product page
6. Targets returning customers
7. Uses custom CSS for featured placement

### UC4: Service Offering Promotion
**Actor:** Service Marketing Team  
**Scenario:** Promote premium or add-on services  
**Steps:**
1. Creates Promo Card for premium service tier
2. Uploads service illustration/image
3. Configures service description and pricing
4. Primary CTA: "Learn More" → service details page
5. Secondary CTA: "Request Demo" → contact form
6. Uses category tag for service classification
7. Targets enterprise/high-value segments

### UC5: Limited-Time Flash Sale
**Actor:** Promotions Manager  
**Scenario:** Drive urgent action with flash sale promotion  
**Steps:**
1. Creates Promo Card with flash sale item
2. Applies "Limited Time" badge (high visibility color)
3. Displays limited stock status
4. Shows significant price reduction
5. Primary CTA: "Buy Now" with urgency messaging
6. Sets short promotional window (hours/1 day)
7. Targets mobile users for mobile-first promotion

---

## 8. Success Criteria

| Criteria | Target | Measurement |
|----------|--------|-------------|
| Component renders correctly on all supported devices | 100% | Manual QA testing |
| Card click-through rate | > 5% baseline | Analytics dashboard |
| Conversion rate improvement vs. static images | > 15% | E-commerce analytics |
| Page load time impact | < 150ms additional | Performance testing |
| Accessibility compliance | WCAG 2.1 AA | Automated testing + manual audit |
| Content manager can create card in < 3 minutes | 90% of cases | User testing |
| Image load optimization | < 100kb average | Performance audit |
| Mobile conversion rate | > 3% | Analytics monitoring |
| Component availability/uptime | 99.9% | Monitoring |
| User engagement (average time on card) | > 2 seconds | Heatmap analytics |

---

## 9. Design Requirements

### Mobile

### Tablet

### Desktop

---

## 10. Timeline & Milestones

| Phase | Duration | Start Date | End Date | Deliverables |
|-------|----------|-----------|---------|--------------|
| **Requirements & Design** | 2 weeks | Feb 9, 2026 | Feb 23, 2026 | Final BRD, Wireframes, Design mockups |
| **Development - Backend** | 4 weeks | Feb 24, 2026 | Mar 23, 2026 | Component architecture, Data models, APIs |
| **Development - Frontend** | 4 weeks | Mar 10, 2026 | Apr 6, 2026 | UI implementation, Responsive CSS, Interactions |
| **Integration** | 2 weeks | Mar 31, 2026 | Apr 13, 2026 | Commerce integration, Analytics setup |
| **QA & Testing** | 3 weeks | Apr 7, 2026 | Apr 27, 2026 | Test cases, Bug fixes, Performance optimization |
| **UAT** | 2 weeks | Apr 14, 2026 | Apr 27, 2026 | UAT sign-off, Training materials |
| **Deployment to Prod** | 1 day | Apr 28, 2026 | Apr 28, 2026 | Production release |
| **Post-launch Support** | 3 weeks | Apr 29, 2026 | May 19, 2026 | Bug fixes, Monitoring, Campaign support |

---

## 11. Acceptance Criteria

- [ ] All Functional Requirements (HIGH priority) implemented and tested
- [ ] WCAG 2.1 AA compliance verified
- [ ] Performance benchmarks met (< 600ms load time)
- [ ] Cross-browser compatibility confirmed
- [ ] Responsive design tested on all devices (mobile, tablet, desktop)
- [ ] Image optimization implemented (lazy loading, responsive sizing)
- [ ] Commerce platform integration functional and tested
- [ ] Analytics tracking functional for impressions, clicks, and conversions
- [ ] Content manager user documentation completed
- [ ] Marketing team training completed
- [ ] A/B testing framework enabled
- [ ] UAT sign-off obtained from stakeholders

---

## 12. Assumptions & Constraints

### Assumptions
- AEM Cloud Service
- Product catalog and pricing data is available via API or backend system
- Commerce platform integration requirements are finalized
- Brand guidelines and design system are established
- Analytics infrastructure (DTM/Launch) is configured
- Image assets will be provided in supported formats

### Constraints
- Component must work within AEM's responsive grid system
- Must comply with existing security and privacy policies
- Limited to publicly available product information (no internal pricing)
- Cannot override core commerce platform functionality
- Must support existing content migration if applicable
- Limited customization beyond provided dialog properties

---

## 13. Risk & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|-----------|
| Commerce platform integration delays | HIGH | MEDIUM | Early API documentation review, parallel development |
| Performance issues with large product catalogs | HIGH | MEDIUM | Implement pagination, lazy loading, caching strategy |
| Image optimization complexity | MEDIUM | MEDIUM | Use AEM DAM features, CDN, automated image service |
| Pricing data sync issues | MEDIUM | MEDIUM | Implement error handling, fallback display, monitoring |
| Accessibility compliance gaps | HIGH | LOW | Early WCAG testing, regular audits, expert review |
| Content manager training gaps | MEDIUM | MEDIUM | Comprehensive documentation, video tutorials, support |
| Browser compatibility issues | MEDIUM | LOW | Extensive cross-browser testing, polyfills |
| Conversion tracking accuracy | MEDIUM | MEDIUM | Implement validation, QA testing, analytics review |

---

## 14. Success Metrics (Post-Launch)

| Metric | Baseline | 30-Day Target | 90-Day Target |
|--------|----------|---------------|---------------|
| Average card CTR | - | > 5% | > 7% |
| Conversion Rate | - | > 2.5% | > 3.5% |
| Average Time on Card | - | > 2s | > 2.5s |
| Page Load Time Impact | < 150ms | < 150ms | < 150ms |
| Mobile vs Desktop Performance | - | Parity | Parity |
| Content Creation Volume | - | > 50 cards/month | > 100 cards/month |
| User Satisfaction Score | - | > 4.0/5.0 | > 4.5/5.0 |

---

## 15. Approval Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Product Manager** | | _________________ | _________ |
| **Marketing Director** | | _________________ | _________ |
| **Technical Lead** | | _________________ | _________ |
| **E-commerce Manager** | | _________________ | _________ |
| **Business Stakeholder** | | _________________ | _________ |

---

## 16. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 9, 2026 | Ryan Pinto | Initial BRD creation |

---

**End of Document**