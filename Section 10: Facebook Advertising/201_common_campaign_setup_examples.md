# **Common Meta Ads Campaign Structures**

The video explains six common campaign structures, when advertisers use them, how budgets are allocated, and how creative testing feeds into scaling.

## **1. Interest-Stacked Campaign**

**Structure:** One campaign → one ad set → multiple ads.

- Combine several relevant interests and behaviours in a single ad set.
- Example: A shoe brand could combine interests related to running shoes, fitness and competitor brands.
- Run multiple creatives: images, videos, carousels or catalog ads.
- Review performance and pause underperforming ads; replace them with new creatives.
- As the budget increases, introduce more creative variations.

**Mermaid diagram:**

```mermaid
flowchart TD
    A[Campaign] --> B[One Ad Set]
    B --> C[Stacked Interests and Behaviours]
    C --> D1[Ad 1 - Image]
    C --> D2[Ad 2 - Video]
    C --> D3[Ad 3 - Carousel]
    C --> D4[Ad 4 - Image]
```

## **2. Broad Targeting Campaign**

**Structure:** One campaign → one ad set → multiple ads.

- Do not add interests, behaviours or job titles.
- Restrict targeting only when necessary, such as age and gender.
- Let Meta's algorithm identify potential customers.
- The instructor highlights broad targeting as particularly effective for e-commerce.
- Use multiple creatives to give Meta different advertising options.

**Mermaid diagram:**

```mermaid
flowchart TD
    A[Campaign] --> B[One Ad Set]
    B --> C[Broad Targeting]
    C --> D[Age and Gender Restrictions Only]
    D --> E[Meta Finds Potential Customers]
    E --> F1[Ad 1]
    E --> F2[Ad 2]
    E --> F3[Ad 3]
    E --> F4[Ad 4]
```
## **3. Separate Prospecting and Retargeting Campaigns**

**Structure:** Two separate campaigns.

**Campaign 1 – Prospecting**

- Target cold audiences using broad targeting.
- Allocate most of the budget to finding new customers.
- Use multiple creatives.

**Campaign 2 – Retargeting**

- Target website visitors who haven't purchased.
- Use catalog ads and creatives that address customer objections.
- Allocate a smaller portion of the budget to retargeting.

**Instructor's example:** $100/day total budget, with $90 for prospecting and $10 for retargeting.

**Mermaid diagram:**

```mermaid
flowchart TD
    A[Ad Account - $100/day] --> B[Prospecting Campaign - $90]
    A --> C[Retargeting Campaign - $10]

    B --> D[Cold Audience - Broad Targeting]
    D --> E[Multiple Ads]

    C --> F[Website Visitors]
    F --> G[Exclude Purchasers]
    G --> H[Catalog Ad]
    G --> I[Objection-Handling Ad]
```
## **4. Campaign Budget Optimization (CBO)**

**Structure:** One campaign → multiple ad sets → multiple ads per ad set.

- Test different audience groups in separate ad sets.
- Example audience groups:
  - Competitor interests: Adidas, Reebok and Converse.
  - Product-related interests: running shoes, fitness accessories and tennis shoes.
  - Broad targeting.
- Meta automatically distributes the campaign budget across ad sets based on performance.
- Advertisers can pause ad sets that consistently underperform.

**Example:** With a $100/day campaign budget, Meta might allocate $5 to one ad set, $50 to another and $45 to the third.

**Mermaid diagram:**

```mermaid
flowchart TD
    A[Campaign - $100/day CBO] --> B[Meta Controls Budget Allocation]

    B --> C[Ad Set 1 - Competitor Interests]
    B --> D[Ad Set 2 - Product Interests]
    B --> E[Ad Set 3 - Broad Targeting]

    C --> C1[Multiple Ads]
    D --> D1[Multiple Ads]
    E --> E1[Multiple Ads]
```
## **5. Ad Set Budget Optimization (ABO)**

**Structure:** One campaign → multiple ad sets with individually controlled budgets.

- Unlike CBO, the advertiser decides how much to spend on each ad set.
- Test interest-stacked, broad and retargeting audiences within one campaign.
- This can cover the full funnel:
  - TOFU: Cold audiences.
  - MOFU: Warm audiences.
  - BOFU: Hot audiences.
- Use different creatives for retargeting audiences.

**Instructor's example:** $100/day total budget, with $40 for interest stacking, $40 for broad targeting and $10 for retargeting. The example leaves $10 unallocated.

**Mermaid diagram:**

```mermaid
flowchart TD
    A[Campaign - $100/day ABO] --> B[Advertiser Controls Each Ad Set Budget]

    B --> C[Interest Stack - $40]
    B --> D[Broad Targeting - $40]
    B --> E[Retargeting - $10]

    C --> F[Cold Audience Ads]
    D --> G[Cold Audience Ads]
    E --> H[Warm and Hot Audience Ads]
```
## **6. Advanced Three-Campaign Structure**



Advanced setup

&#x20;Instructor recommends a larger budget, around $200/day or more.



This structure separates scaling, retargeting and creative testing.

**Campaign 1 – Scaling**

- Broad targeting with relevant age and gender restrictions.
- Use proven winning creatives, not untested ads.
- Instructor's example: 8–10 ads.

**Campaign 2 – Retargeting**

- Target website visitors, add-to-cart users and social media engagers.
- Combines warm and hot audiences.
- Use 3–4 different creatives, such as catalog and video ads.
- Instructor recommends allocating 10–20% of the total budget, depending on the business.

**Campaign 3 – Creative Testing**

- Use ABO so each ad set receives a controlled budget.
- Keep targeting identical across ad sets.
- Put one different creative in each ad set.
- Compare creative performance and identify winners.
- Move winning creatives into the scaling campaign.
- Continue testing new creatives.

**Mermaid diagram:**

```mermaid
flowchart TD
    A[Ad Account] --> B[Scaling Campaign]
    A --> C[Retargeting Campaign]
    A --> D[Creative Testing Campaign]

    B --> E[Broad Targeting]
    E --> F[Proven Winning Ads]

    C --> G[Website Visitors]
    C --> H[Add to Cart]
    C --> I[Social Media Engagers]
    G --> J[Retargeting Creatives]
    H --> J
    I --> J

    D --> K[ABO - Identical Targeting]
    K --> L[Ad Set 1 - Creative 1]
    K --> M[Ad Set 2 - Creative 2]
    K --> N[Ad Set 3 - Creative 3]
    K --> O[Ad Set 4 - Creative 4]

    L --> P[Compare Results]
    M --> P
    N --> P
    O --> P

    P --> Q[Identify Winning Creative]
    Q --> R[Move Winner to Scaling Campaign]
```
### **Creative testing example**

The instructor suggests adjusting the test duration based on the budget allocated to each ad set:

| Budget per ad set | Suggested testing period |
| ----------------- | ------------------------ |
| $5/day            | Longer than two weeks    |
| $10/day           | Around two weeks         |
| $20/day           | Around one week          |
| $50/day           | Around 2–3 days          |

These are instructor-provided examples, not fixed testing rules.

## **7. Real Campaign Examples Shown by the Instructor**

### **A. Lead-generation campaign**

- One campaign and one ad set.
- Interest stacking related to real estate.
- Multiple active ads.
- Advantage+ placements.
- The instructor showed a campaign spending around $200–$250/day and generating leads.

### **B. E-commerce campaign**

- One campaign with interest-stacked targeting.
- The instructor tested broad targeting against interest stacking.
- Interest stacking performed better in the example.
- Three different ads were running: a catalog carousel and video/static creatives.
- Daily budget was approximately $47.

### **C. Brand-awareness and full-funnel campaign**

A large brand requested separate campaigns for different funnel objectives:

- Awareness campaign: reach new audiences who had not interacted with the brand.
- Traffic campaign: reach warm audiences and generate landing page views.
- Creative-testing campaign: test new advertising creatives.
- Sales campaign: target users closer to purchasing.

### **D. Local gym campaigns**

- Separate traffic campaigns for different gym locations.
- Each campaign used a 4 km radius around its location.
- Traffic objective was used because the gym's website software did not support conversion tracking.
- Clicks and CTR were the primary KPIs.
- Underperforming creatives were candidates for replacement.

## **8. Key Concepts to Remember**

| Concept           | Meaning                                                     |
| ----------------- | ----------------------------------------------------------- |
| Interest stacking | Combining multiple related interests in one ad set          |
| Broad targeting   | Targeting without interests or behaviours                   |
| Prospecting       | Finding new potential customers                             |
| Retargeting       | Reaching people who previously interacted with the business |
| CBO               | Meta controls budget distribution across ad sets            |
| ABO               | Advertiser controls each ad set's budget                    |
| Creative testing  | Comparing different creatives to find winners               |
| Scaling           | Increasing investment in proven-performing ads              |

## **Final Takeaways**

1. Start with a simple campaign structure rather than creating too many campaigns and ad sets.
2. Test broad targeting and interest stacking where appropriate.
3. Choose CBO when you want Meta to distribute the budget; choose ABO when you need direct control over ad set spending.
4. Separate prospecting, retargeting and creative testing when the budget and business requirements justify it.
5. Move proven creatives into scaling campaigns.
6. Campaign structure alone does not guarantee success. Finding effective creatives is a major driver of performance.

**Important:** The instructor's budget thresholds, creative counts and campaign structures are recommendations based on their experience. They are not universal Meta requirements. Actual results depend on the objective, conversion volume, audience size, budget and campaign performance.
