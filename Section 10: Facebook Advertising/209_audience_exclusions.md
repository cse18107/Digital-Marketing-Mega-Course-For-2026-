# **Meta Ads – Audience Exclusions**

## **1. What Are Audience Exclusions?**

Audience exclusions prevent specific groups of people from being included in an ad campaign.

The main purpose is to avoid spending acquisition budget on people who have already purchased or interacted with the brand when the campaign is intended to reach new customers.

**Why exclusions matter:**

Meta optimizes towards the campaign's selected performance goal, such as purchases. However, it may generate purchases from existing customers rather than acquiring new ones.

A campaign can therefore report strong sales and ROAS without delivering enough new customers.

**Key distinction:**

- **Sales objective:** Generate purchases.
- **Customer acquisition objective:** Acquire new customers.

These are not necessarily the same outcome.

## **2. Limitations of Audience Exclusions**

Exclusions are not guaranteed to be 100% accurate.

Audience data can have gaps, particularly when based on website activity tracked through Pixel or server-side integrations.

Meta-platform engagement data is generally more directly observable because the interactions happen within Meta.

Treat exclusions as a way to reduce unwanted audience overlap, not as an absolute guarantee that excluded people will never see an ad.

## **3. Common Exclusion Strategies**

| Exclude                            | When to use                                           |
| ---------------------------------- | ----------------------------------------------------- |
| Previous purchasers                | When the campaign focuses on acquiring new customers  |
| Website visitors                   | When running a cold-audience or TOFU campaign         |
| Engaged users                      | When trying to reach people unfamiliar with the brand |
| Overlapping Custom Audiences       | When avoiding duplicate audience targeting            |
| Specific demographics or locations | When they are outside the campaign's target market    |

Choose exclusions according to the campaign objective. For example, excluding previous purchasers may be inappropriate for a repeat-purchase or upselling campaign.

## **4. Case Study: Pet Food Brand**

**Business situation:**

- The brand sells pet food.
- Customers tend to purchase repeatedly from the same brand.
- The business already generates repeat purchases organically.
- Its main advertising objective is acquiring new customers.

**Problem:**

Meta was attributing some repeat purchases to its advertising campaigns.

The attribution setup included a 7-day click and 1-day view window. This means purchases could be attributed to an ad after someone clicked it within the previous seven days or viewed it within the previous one day, subject to Meta's attribution rules.

As a result:

- Existing customers could see ads and purchase again.
- Meta could attribute those purchases to advertising.
- Reported ROAS could look strong.
- The business might acquire fewer new customers than expected.

### **Solution: Multiple Exclusion Layers**

The campaign used several exclusion sources:

1. Uploaded the historical Shopify customer/purchaser list.
2. Excluded purchasers from the previous 180 days using website event data.
3. Excluded the email marketing customer list.
4. Updated the Shopify customer list every two weeks to include newly acquired customers.

The purpose was to reduce existing-customer purchases being counted as acquisition performance.

### **Measuring success**

ROAS was not the primary success metric.

| Metric                          | Purpose                                |
| ------------------------------- | -------------------------------------- |
| New customers acquired          | Primary measure of acquisition success |
| Customer Acquisition Cost (CAC) | Primary efficiency measure             |
| ROAS                            | Secondary performance measure          |

Shopify and Google Analytics 4 were used to assess new customer acquisition and attribution.

**Key lesson:** When the goal is customer acquisition, evaluate how many new customers advertising generates, not just how much revenue Meta attributes to ads.

## **5. How to Exclude Custom Audiences in an Ad Set**

The demonstrated workflow:

1. Open the relevant campaign and edit its Ad Set.
2. Navigate to the audience settings.
3. Switch to the setup that exposes the audience exclusion controls.
4. Find the **Exclude Custom Audiences** section.
5. Select the audiences to exclude.
6. Save or publish the changes.

Example:

Customer acquisition targeting

| Audience setting | Selection              |
| ---------------- | ---------------------- |
| Include          | Lookalike Audience     |
| Exclude          | Website visitors       |
| Exclude          | Previous purchasers    |
| Exclude          | Existing customer list |

This reduces the likelihood of spending prospecting budget on people who already know or have purchased from the brand.

## **6. Audience Segments: Reporting Existing Customers and Engaged Audiences**

Audience exclusions control targeting. **Audience Segments reporting** helps analyse how much campaign performance comes from existing customers and engaged audiences.

This is useful when using broad targeting or a consolidated campaign rather than separate prospecting and retargeting campaigns.

### **Define audience segments**

At the campaign level, configure the relevant audience segments:

- **Existing customers:** Add customer/purchaser Custom Audiences.
- **Engaged audiences:** Add relevant audiences such as website visitors or other available engagement groups.

These definitions are used for reporting and analysis; they are not the same as targeting exclusions.

### **View the audience segment breakdown**

1. Open Ads Manager.
2. Go to the campaign reporting view.
3. Select **Breakdown**.
4. Navigate to **By Time → Demographics → Audience Segments**.
5. Review the performance breakdown.

This can help identify:

- How much purchase value comes from existing customers.
- How much performance comes from engaged audiences.
- How much performance comes from other audience groups.

Reporting workflow

```mermaid
flowchart TD
    A["Configure Audience Segments"] --> B["Define Existing Customers"]
    A --> C["Define Engaged Audiences"]

    B --> D["Run Campaign"]
    C --> D

    D --> E["Ads Manager"]
    E --> F["Breakdown"]
    F --> G["By Time"]
    G --> H["Demographics"]
    H --> I["Audience Segments"]
    I --> J["Analyse Performance"]
```

## **7. Exclusions vs Audience Segment Reporting**

| Feature      | Exclusions                         | Audience Segments                          |
| ------------ | ---------------------------------- | ------------------------------------------ |
| Purpose      | Control who should not be targeted | Analyse audience contribution              |
| Used for     | Campaign targeting                 | Performance reporting                      |
| Example      | Exclude previous purchasers        | Measure purchases from previous purchasers |
| Main benefit | Reduce unwanted audience overlap   | Understand where results originate         |

## **Key Takeaways**

- Meta optimizes towards the selected performance goal, not necessarily new-customer acquisition.
- Strong ROAS does not automatically mean strong customer acquisition.
- Exclude existing customers when the campaign's objective is acquiring new customers.
- Use multiple customer-data sources to reduce gaps in exclusions.
- Refresh customer lists periodically as new customers are acquired.
- Exclusions reduce audience overlap but are not guaranteed to be perfect.
- Track new customers and CAC alongside ROAS.
- Use Audience Segments reporting to distinguish existing customers from engaged and other audiences.
