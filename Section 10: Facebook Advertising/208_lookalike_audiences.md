# **Meta Ads – Lookalike Audiences**

## **1. What are Lookalike Audiences?**

Lookalike Audiences help Meta find new people who resemble an existing audience called a **Seed Audience**.

The seed audience is usually a Custom Audience containing people who have already interacted with or purchased from a business.

Meta uses machine learning to identify similarities between the seed audience and potential new customers.

**Examples of seed audiences:**

- Previous purchasers.
- Top 10% highest-spending customers.
- Website visitors who added products to their carts.
- People who engaged with videos.
- Instagram engagers.
- High-quality leads who eventually converted.

## **2. How Lookalike Audiences Work**

Three main inputs are required:

1. **Seed Audience:** The existing Custom Audience used as the source.
2. **Location:** The country where Meta should find similar people.
3. **Similarity percentage:** Defines how closely the new audience should resemble the seed audience.

### **Similarity percentage**

Meta allows Lookalike Audience ranges from 0% to 10%.

| Range | Audience characteristics                            |
| ----- | --------------------------------------------------- |
| 0–1%  | Closest match; generally smaller audience           |
| 0–3%  | Broader audience                                    |
| 3–6%  | Wider reach                                         |
| 6–10% | Broader audience with potentially weaker similarity |

A smaller percentage means closer similarity, not necessarily better campaign performance.

**Important:** A 1% Lookalike Audience does not automatically perform better than a 3–6% audience. Different ranges should be tested.

## **3. Importance of Seed Audience Quality and Size**

The seed audience provides the data Meta uses to identify similarities.

Examples:

- 1,000 previous purchasers provide fewer data points.
- 100,000 previous purchasers provide a larger dataset for identifying common characteristics.

A useful seed audience should contain people who represent the business's desired customers.

**Prefer high-quality seed audiences**, such as:

- Actual purchasers rather than all leads.
- High-value customers.
- Qualified leads who converted.
- Customers with strong purchase intent.

A larger seed audience can provide more data, but quality and relevance also matter.

## **4. When to Use Lookalike Audiences**

Common use cases:

| Business type                           | Potential seed audience                   |
| --------------------------------------- | ----------------------------------------- |
| Lead generation                         | Leads who converted into customers        |
| High-ticket e-commerce                  | High-value purchasers                     |
| E-commerce with purchase history        | Previous customers                        |
| Newer businesses with limited purchases | Website visitors or social media engagers |

For low-ticket e-commerce, Lookalike Audiences may not always be cost-effective. Their performance depends on the product, market, competition, seed quality and campaign economics.

For lead generation, using converted leads as the seed can help Meta find people resembling customers rather than simply people who submit forms.

## **5. Creating a Lookalike Audience**

**Creation process:**

1. Open Ads Manager and go to the Ad Set.
2. Select an existing Custom Audience as the seed.
3. Use the option to create a Lookalike Audience.
4. Select the target country.
5. Choose the similarity percentage.
6. Review the estimated audience size.
7. Create the audience.

The demonstrated example uses:

- Seed: Website visitors from the last 180 days.
- Location: Australia.
- First audience: 0–3%.
- Additional audiences: 3–6% and 6–9%.

The example also tests a 0–5% range using Instagram engagement from the last 90 days.

### **Example audience testing structure**

| Ad Set   | Lookalike range | Seed audience    |
| -------- | --------------- | ---------------- |
| Ad Set 1 | 0–3%            | Website visitors |
| Ad Set 2 | 3–6%            | Website visitors |
| Ad Set 3 | 6–9%            | Website visitors |

Keep the seed audience consistent when comparing percentage ranges. This helps isolate the effect of the audience range.

## **6. Keep Lookalike and Interest Targeting Separate**

The demonstrated campaign structure uses separate Ad Sets for Lookalike and interest-based targeting.

This makes it easier to compare performance and understand which audience strategy is producing results.

```mermaid
flowchart TD
    A["Campaign"] --> B["Ad Set 1: Lookalike"]
    A --> C["Ad Set 2: Interest Targeting"]

    B --> D["Lookalike 0–3%"]
    B --> E["Lookalike 3–6%"]
    B --> F["Lookalike 6–9%"]

    C --> G["Selected Interests"]
```
## **7. Exclude the Original Seed Audience**

A Lookalike Audience is intended to find new people similar to the seed audience.

However, the seed audience may also be reached through campaign delivery, depending on the audience setup and Meta's delivery behaviour.

If the goal is strictly customer acquisition, exclude the original seed audience where the relevant controls allow it.

**Example:**

- Included: Lookalike Audience based on Instagram engagement.
- Excluded: Original Instagram engagement audience.

```mermaid
flowchart TD
    A["Original Custom Audience"] --> B["Create Lookalike Audience"]
    B --> C["Find Similar New People"]

    C --> D["Include Lookalike Audience"]
    A --> E["Exclude Original Seed Audience"]

    D --> F["Prospecting Campaign"]
    E --> F
```
This is particularly useful when the objective is to reach people who have not already interacted with the brand.

## **Key Takeaways**

- A Lookalike Audience is built from a Custom Audience called a seed audience.
- Meta uses machine learning to find similar people in a selected location.
- Smaller percentages indicate closer similarity, not guaranteed better results.
- Seed audience quality and size both matter.
- Converted leads and high-value purchasers can be stronger seeds than unqualified leads.
- Test different percentage ranges rather than assuming 1% is best.
- Keep Lookalike and interest targeting separate when comparing their performance.
- Exclude the original seed audience when the goal is to reach new prospects.
