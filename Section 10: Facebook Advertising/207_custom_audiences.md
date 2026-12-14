# **Meta Ads – Custom Audiences**

## **1. What are Custom Audiences?**

Custom Audiences allow you to target people your business already knows or who have previously interacted with your business.

Unlike Core Audiences, which use demographics, interests and behaviours to find potential customers, Custom Audiences use existing customer or engagement data.

**Examples:**

- Website visitors
- People who engaged with Facebook or Instagram content
- Video viewers
- People who opened but didn't submit a lead form
- App users
- Existing customers from an uploaded list
- Offline customers

## **2. Types of Custom Audiences**

| Audience source      | Examples                                                                                  |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **Website**          | Visitors who didn't purchase, Add to Cart users, checkout abandoners, previous purchasers |
| **Meta engagement**  | People who liked, commented on or shared posts; video viewers; Instagram profile engagers |
| **Lead forms**       | People who opened an instant form but didn't submit it                                    |
| **App activity**     | App installers, inactive users, in-app purchasers, users reaching a particular game level |
| **Customer list**    | Existing customers or leads uploaded using email addresses and phone numbers              |
| **Offline activity** | In-store customers, seminar attendees and other offline leads                             |

### **Website audiences**

Website Custom Audiences can be created using website activity tracked through Meta Pixel and/or Conversions API (CAPI).

Examples:

- Visited the homepage but didn't purchase.
- Added a product to the cart but didn't purchase.
- Started checkout but didn't complete the purchase.
- Purchased a product and can be targeted for cross-selling or upselling.

### **Meta engagement audiences**

These audiences are based on interactions within Meta platforms, such as:

- People who engaged with Facebook or Instagram posts.
- People who watched a specified percentage of a video.
- People who engaged with ads.
- People who visited an Instagram profile.
- People who opened a lead form but didn't submit it.

These audiences don't depend on website Pixel tracking because the engagement happens within Meta.

**Important:** Platform engagement data is generally more directly observable by Meta than website activity, but it should not be assumed to be 99% accurate.

### **App activity audiences**

Useful when a business has an app integrated with Meta's app event tracking.

Examples:

- Installed the app but never opened it.
- Active users who made an in-app purchase.
- Users who reached a particular level in a game.

### **Offline activity audiences**

Offline customer information can be used to create audiences.

Examples:

- Customers who purchased from physical stores.
- People who attended an offline seminar.
- Leads collected through in-person events.

Customer information such as email addresses and phone numbers can be uploaded to Meta for audience matching.

## **3. Creating a Custom Audience from Lead Forms**

A useful retargeting audience is people who opened an instant form but didn't submit it.

**Creation process:**

1. Open Audience Manager.
2. Select **Create Audience → Custom Audience**.
3. Choose **Lead Form**.
4. Select the relevant event: people who opened the form but didn't submit it.
5. Select the lead forms to include.
6. Set the audience retention period.
7. Optionally exclude people who opened and submitted the form.
8. Name and create the audience.

Example configuration

| Setting        | Selection                               |
| -------------- | --------------------------------------- |
| Audience event | Opened form but didn't submit           |
| Forms          | All relevant lead forms                 |
| Retention      | 90 days (maximum shown in this account) |
| Exclusion      | People who opened and submitted         |

The resulting audience can be selected at the Ad Set level under **Custom Audiences**.

**Note:** Audience size estimates are not exact. A small estimated audience does not necessarily mean the audience cannot be used.

## **4. Creating a Custom Audience from a Customer List**

You can upload existing customer or lead information to create a Custom Audience.

**Creation process:**

1. Open Audience Manager.
2. Select **Create Audience → Custom Audience**.
3. Choose **Customer List**.
4. Download Meta's sample template.
5. Prepare your customer data using the required column headers.
6. Upload the file and complete the matching process.

### **Customer list fields**

Common identifiers include:

- Email address
- Phone number, including country code
- First name and last name
- Country and other available customer information

The more accurate matching information available, the better the potential audience matching.

### **Customer value**

You can also include purchase-value information.

Example:

| Customer  | Purchase value |
| --------- | -------------- |
| Elizabeth | $20            |
| Andrew    | $1,000         |

Purchase-value data can help Meta distinguish higher-value customers when creating value-based Lookalike Audiences.

**File formats:** The demonstrated upload process supports CSV and TXT files.

## **5. Using Custom Audiences in Ad Sets**

After creating a Custom Audience:

1. Open an existing or new campaign.
2. Edit the relevant Ad Set.
3. Find the **Custom Audiences** section.
4. Search for the audience by name.
5. Select it to include it in the targeting.

Custom Audiences can also be combined with other targeting options, depending on the campaign's audience settings.

## **6. Custom Audience Sources in Meta**

The available sources depend on the assets and integrations connected to the ad account.

| Source             | What it can be used for                    |
| ------------------ | ------------------------------------------ |
| Website            | Website visitors and website events        |
| App activity       | People who performed actions inside an app |
| Customer list      | Uploaded customer or lead information      |
| Offline activity   | Offline customer events                    |
| Instagram account  | Instagram engagement                       |
| Facebook Page      | Facebook Page engagement                   |
| Video              | Video viewers                              |
| Lead form          | Instant form interactions                  |
| Instant Experience | Interactions with Instant Experiences      |
| Facebook listings  | Relevant Marketplace listing activity      |
| Shopping           | Relevant shop activity                     |

Website-based audiences require website event tracking to be configured. App-based audiences require the relevant app integration and event tracking.

## **7. Custom Audience Workflow**

```mermaid
flowchart TD
    A["Business data and interactions"] --> B["Create Custom Audience"]

    B --> C["Website activity"]
    B --> D["Meta engagement"]
    B --> E["Lead forms"]
    B --> F["App activity"]
    B --> G["Customer list"]
    B --> H["Offline activity"]

    C --> I["Select audience in Ad Set"]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J["Run retargeting campaign"]
```

## **Key Takeaways**

- Core Audiences help Meta find people based on demographics, interests and behaviours.
- Custom Audiences target people your business already knows or who have interacted with it.
- Website audiences rely on Pixel and/or CAPI event data.
- Meta engagement audiences use interactions within Facebook and Instagram.
- Lead form audiences can target people who opened a form but didn't submit it.
- Customer lists allow businesses to use existing customer and lead information.
- Purchase-value data can support value-based Lookalike Audiences.
- Custom Audiences can be selected directly at the Ad Set level.
