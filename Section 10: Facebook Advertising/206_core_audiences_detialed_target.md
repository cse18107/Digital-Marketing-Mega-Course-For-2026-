# **Meta Ads Audience Targeting**

## **1. Core Audience (Detailed Targeting)**

Core Audience, also known as Detailed Targeting, uses predefined audience attributes to reach potential customers.

It includes three main categories:

- **Demographics:** Information about people's life circumstances.
- **Interests:** Topics, activities and subjects people engage with.
- **Behaviours:** Actions and patterns observed online or offline.

Meta uses available signals and activity to determine which users may belong to these audience categories.

## **2. Types of Detailed Targeting**

### **A. Demographics**

Demographics describe people's characteristics and life circumstances.

Examples:

- Education and field of study.
- Financial situation.
- Parents and children's age groups.
- Employment status.
- Business ownership.
- People who work from home.

### **B. Interests**

Interests are based on topics and content people engage with on Meta platforms.

Examples:

- Fitness and wellness.
- Travel.
- Luxury goods.
- Entrepreneurship.
- Sports.
- Entertainment.

**Example:** Someone who frequently engages with basketball content may be associated with basketball-related interests.

### **C. Behaviours**

Behaviours represent patterns of online or offline activity.

Examples:

- Engaged shoppers.
- Mobile device users.
- Frequent travellers.
- Business-related behaviours.
- Anniversary-related audiences.

**Example:** Engaged shoppers may include people who have clicked certain shopping-related calls to action. It doesn't necessarily mean they have completed a purchase.

Note: Audience categories and available targeting options depend on Meta's current platform, market and account eligibility. These signals are not guaranteed to describe every person accurately.

## **3. Age, Gender and Location**

These are important audience controls.

- **Location:** Defines the geographical area you want to reach.
- **Age:** Sets the minimum age restriction and other available age controls.
- **Gender:** Helps define the intended audience where applicable.

Information supplied by users and platform signals can be inaccurate, so these attributes are not guaranteed to be perfect.

## **4. Audience Controls vs Audience Suggestions**

Meta distinguishes between strict audience controls and suggested audience signals.

### **Audience Controls**

Controls define boundaries Meta must respect.

Examples:

- Selected location.
- Minimum age.
- Other available eligibility restrictions.

### **Audience Suggestions**

Detailed targeting interests and behaviours can act as suggestions to Meta's delivery system rather than strict restrictions.

This means Meta may reach people outside the suggested interests when audience expansion is enabled or applicable.

**Important:** Detailed targeting does not always work as a strict boundary, even when you select specific interests.

## **5. Detailed Targeting: OR vs AND Logic**

Two important functions help combine audience interests.

### **A. Include People – OR Logic**

When multiple interests are added in the same targeting group, a person can match any one of them.

Example: Fitness OR Vegan Food.

### **B. Define Further – AND Logic**

Define Further adds another condition that the audience must also match.

Example: Fitness AND Vegan Food.

**Mermaid diagram:**

```mermaid
flowchart TD
    A["Detailed Targeting"] --> B["Include People"]
    B --> C["Interest 1: Fitness"]
    B --> D["Interest 2: Vegan Food"]
    C --> E["OR Logic"]
    D --> E

    E --> F["Define Further"]
    F --> G["Must Also Match"]
    G --> H["Interest: Health and Wellness"]
    H --> I["Final Audience"]
```
### **Example: High-Protein Vegan Food Business**

| Targeting setup                      | Audience logic         |
| ------------------------------------ | ---------------------- |
| Fitness + Vegan Food                 | Fitness OR Vegan Food  |
| Fitness + Define Further: Vegan Food | Fitness AND Vegan Food |

The second setup narrows the audience to people matching both conditions.

## **6. Audience Narrowing Example – B2B Lead Generation**

Suppose you are advertising a service for businesses in the manufacturing industry.

**Initial targeting:**

\- Small business owners.

**Define Further:**

\- Manufacturing industry.

This creates an intersection of business owners and people matching the manufacturing interest.

However, the audience may become too small.

To expand it, add related decision-maker signals:

- Entrepreneurship.
- Business.
- Small business finance.
- Owner.
- CEO.
- Director.
- Founder.
- Managing director.

These additional options are combined using OR logic within their respective targeting groups.

**Mermaid diagram:**

```mermaid
flowchart TD
    A["Include People"] --> B["Business Owners"]
    B --> C["OR: Related Decision Makers"]
    C --> D["Founder"]
    C --> E["CEO"]
    C --> F["Director"]
    C --> G["Managing Director"]

    B --> H["Define Further"]
    C --> H
    H --> I["Manufacturing Industry"]
    I --> J["Final Target Audience"]
```
## **7. Audience Size and Narrowing**

Narrowing targeting increases audience relevance but reduces audience size.

Example from the lesson:

- Initial audience: Approximately 10 million.
- After adding a manufacturing condition: Approximately 255,000–300,000.
- After adding related business-owner and decision-maker interests: Approximately 1 million or more.

A very narrow audience may limit delivery and reduce the algorithm's room to optimize.

The lesson uses approximately 1 million as a general audience-size guideline for large markets, not a universal requirement.

## **8. Practical Audience Targeting Workflow**

```mermaid
flowchart TD
    A["Start: Create Ad Set"] --> B["Set Audience Controls"]
    B --> C["Select Location"]
    C --> D["Set Minimum Age"]
    D --> E["Choose Gender if Relevant"]
    E --> F["Add Detailed Targeting"]

    F --> G["Select Demographics"]
    F --> H["Select Interests"]
    F --> I["Select Behaviours"]

    G --> J["Combine Related Signals"]
    H --> J
    I --> J

    J --> K{"Need More Specific Targeting?"}
    K -->|Yes| L["Define Further - AND"]
    K -->|No| M["Review Audience Size"]
    L --> M

    M --> N["Evaluate Targeting Relevance"]
    N --> O["Launch and Monitor Campaign"]
```
## **9. Important Takeaways**

1. Core Audience targeting includes demographics, interests and behaviours.
2. Demographics describe people's life circumstances.
3. Interests are based on topics and engagement signals.
4. Behaviours represent observed activity and patterns.
5. Audience controls establish restrictions; detailed targeting may act as suggestions.
6. Multiple interests in the same group generally use OR logic.
7. Define Further introduces AND logic and narrows the audience.
8. Avoid excessive audience narrowing, particularly when it creates very small audiences.
9. Combine related interests and decision-maker signals when appropriate for the business.
10. Evaluate audience quality and campaign performance rather than relying only on estimated audience size.

**Core concept:** Audience targeting is about combining relevant audience signals while giving Meta enough flexibility to find potential customers.
