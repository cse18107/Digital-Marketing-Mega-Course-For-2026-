# **Meta Ads Retargeting – Fundamentals**

## **1. What Is Retargeting?**

Retargeting means showing ads to people who have already interacted with your brand or business.

These people may have:

- Visited your website.
- Viewed your products.
- Added products to their cart.
- Engaged with your Instagram or Facebook content.
- Watched your videos.
- Opened your lead forms.
- Purchased from your business.

**Objective:** Bring previously engaged people back and encourage them to take the desired action, such as making a purchase.

## **2. Four Sources of Retargeting Audiences**

### **A. Meta Pixel**

- Meta Pixel tracks website activities through browser-side events.
- Examples: ViewContent, AddToCart, InitiateCheckout and Purchase.
- These events allow advertisers to create Custom Audiences.
- Example: Target people who added products to their cart but didn't purchase.

### **B. Conversions API (CAPI)**

- CAPI sends website or customer events to Meta through a server-side connection.
- Shopify can integrate with Meta to send these events.
- Pixel and CAPI can work together to improve event measurement and data sharing.
- Deduplication helps prevent the same event being counted twice.

### **C. Meta Platform Engagement**

You can retarget people who interacted with your business within Meta platforms.

Examples:

- Instagram account engagers.
- Facebook page engagers.
- People who liked or interacted with ads.
- Video viewers.
- People who opened lead forms.

### **D. First-Party Data**

First-party data is customer information collected directly by your business.

Examples:

- Customer email addresses.
- Customer phone numbers.
- Existing customer lists.
- In-store customer records.

**Process:** Upload eligible customer information to Meta and create a Custom Audience to reach matching users.

Example: A physical retail store collects customer email addresses during purchases and uses the list for online retargeting.

## **3. Retargeting Data Sources – Diagram**

```mermaid
flowchart TD
    A["Retargeting Audiences"] --> B["Website Tracking"]
    A --> C["Meta Engagement"]
    A --> D["First-Party Data"]

    B --> E["Meta Pixel"]
    B --> F["Conversions API"]

    C --> G["Instagram Engagers"]
    C --> H["Facebook Engagers"]
    C --> I["Video Viewers"]
    C --> J["Lead Form Openers"]

    D --> K["Customer Email Lists"]
    D --> L["Customer Phone Lists"]

    E --> M["Custom Audiences"]
    F --> M
    G --> M
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M

    M --> N["Retargeting Ads"]
```
## **4. Why Does Retargeting Work?**

Meta advertising is primarily interruption-based marketing.

- People are usually scrolling through Facebook or Instagram rather than actively searching for a product.
- Some users purchase immediately after seeing an ad, but many leave without taking action.
- A purchase may require multiple interactions or touchpoints with a brand.
- Retargeting reminds potential customers about products they previously viewed or considered.

**Example:**

1. A person sees a T-shirt advertisement on Instagram.
2. They visit the website and view the product.
3. They leave without purchasing.
4. Later, they see an advertisement for the same T-shirt.
5. The reminder brings the product back to their attention and may encourage them to purchase.

## **5. Customer Journey – Retargeting Example**

```mermaid
flowchart TD
    A["User Sees Meta Ad"] --> B["Visits Website"]
    B --> C["Views Product"]
    C --> D{"Purchases?"}

    D -->|Yes| E["Customer"]
    D -->|No| F["Leaves Website"]

    F --> G["Added to Retargeting Audience"]
    G --> H["Sees Retargeting Ad"]
    H --> I{"Purchases Now?"}

    I -->|Yes| E
    I -->|No| J["Continue Relevant Follow-up"]
```
## **6. Important Takeaways**

- Retargeting focuses on people who have already shown some interest in your business.
- Four audience sources covered: Pixel, CAPI, Meta platform engagement and first-party data.
- Pixel and CAPI support website-event-based audience creation.
- Meta engagement audiences allow retargeting without relying exclusively on website tracking.
- First-party customer lists help businesses use their existing customer relationships.
- Retargeting provides additional touchpoints that can help move potential customers toward purchasing.

**Key idea:** Prospecting introduces your brand to potential customers; retargeting brings previously engaged people back to encourage action.

*The instructor mentions that purchases may require 5–8 touchpoints. Treat this as an illustrative marketing observation, not a fixed rule for every customer or business.*
