# **Meta Ads Retargeting: Complete Practical Guide**

Retargeting is one of the most important techniques in performance marketing, particularly for e-commerce and D2C businesses.

The central idea is simple:

**Instead of showing the same advertisement to everyone, you show relevant advertisements to people based on their previous interactions with your business.**

For example, imagine someone visits your Lane&Life website, explores an oversized T-shirt, adds it to their cart, but doesn't purchase.

You don't want to keep showing that person an advertisement introducing Lane&Life for the first time.

You want to show them something more relevant:

- The T-shirt they previously viewed.
- Customer reviews of that T-shirt.
- Product benefits and sizing information.
- An offer, if commercially appropriate.

This is retargeting.

## **1. Understand the complete retargeting architecture**

Before configuring campaigns, understand these four components.

**1. User interactions**

People visit your website, watch videos, engage with social media, submit forms or purchase products.

**2. Audience data sources**

Meta Pixel, Conversions API, Instagram/Facebook engagement, video engagement, lead forms and customer lists.

**3. Custom Audiences**

Create groups of people based on their previous interactions and selected time windows.

**4. Retargeting campaigns**

Include relevant audiences, exclude converted users and deliver ads designed for their current buying stage.

There are three important concepts:

| Concept              | Meaning                                                           |
| -------------------- | ----------------------------------------------------------------- |
| Audience source      | Where the interaction or customer data originates                 |
| Custom Audience      | The group created from that source                                |
| Retargeting campaign | The campaign that targets that group with relevant advertisements |

For example:

- Source: Website.
- Custom Audience: People who viewed a product in the last 14 days.
- Campaign: Sales.
- Ad Set: Include product viewers, exclude purchasers.
- Ad: Show the previously viewed product and customer reviews.

## **2. The three stages of a retargeting funnel**

We will use a clothing e-commerce business throughout this guide.

**TOFU – Top of Funnel**

Discovery

# **People discovering your brand**

- Video viewers.
- Facebook and Instagram engagers.
- Website visitors.
- People interacting with your content.\
  **Goal:** Build awareness and move people towards product consideration.

Interest and consideration

**MOFU – Middle of Funnel**

Consideration

# **People considering your products**

- Product viewers.
- Category visitors.
- People who watched substantial portions of product videos.
- People who engaged with product advertisements.
- People who opened lead forms but did not submit.\
  **Goal:** Build purchase confidence.

Purchase intent

**BOFU – Bottom of Funnel**

Conversion

# **People close to purchasing**

- Add-to-cart users.
- Checkout initiators.
- High-intent enquiries.
- Qualified leads.\
  **Goal:** Convert interested people into customers.

Successful purchase

**Customer**

Move into retention and repeat-purchase campaigns.

One important distinction: TOFU, MOFU and BOFU are marketing classifications, not fixed Meta audience types. You can define your own funnel stages based on actual customer behaviour.

Also, someone who watches a video might already be a customer. Funnel stages are useful planning models, not guaranteed descriptions of every person's intent.

# **3. Audience sources: All the ways to build retargeting audiences**

Meta provides several sources for creating Custom Audiences.

The most important thing to understand is that **you don't need to run an advertisement to collect every type of audience.**

Some audiences are collected from organic activity, some from paid advertisements, some from your website, and some from your own customer database.

Let's examine each source.

## **3.1 Website visitors – Meta Pixel**

Essential for e-commerce

This is one of the most useful retargeting sources.

Imagine someone visits your Lane&Life website after discovering your brand through Instagram.

You want to identify the different actions they take.

### **How does data collection work?**

You install the Meta Pixel on your website.

The Pixel is a JavaScript tracking code that sends website activity to Meta.

For example:

| User action           | Event            |
| --------------------- | ---------------- |
| Opens homepage        | PageView         |
| Views T-shirt product | ViewContent      |
| Searches products     | Search           |
| Adds T-shirt to cart  | AddToCart        |
| Starts checkout       | InitiateCheckout |
| Completes purchase    | Purchase         |
| Submits contact form  | Lead             |

Meta supports standard events as well as custom events.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://eventsmanager.facebook.com\&sz=32)

Meta for Business+1



### **Example workflow**

```mermaid
flowchart TD
    A[User discovers Lane&Life] --> B[Visits Website]
    B --> C[Meta Pixel Executes]
    C --> D[PageView Event]
    D --> E[Views T-shirt]
    E --> F[ViewContent Event]
    F --> G[Adds to Cart]
    G --> H[AddToCart Event]
    H --> I[Leaves Website]
    I --> J[Custom Audience Membership]
    J --> K[Retargeting Advertisement]
```

### **Different audiences you can create**

You can create multiple audiences from the same Pixel.

| Custom Audience      | Rule                               | Funnel stage |
| -------------------- | ---------------------------------- | ------------ |
| All website visitors | Anyone who visited your website    | TOFU         |
| Homepage visitors    | Visited homepage                   | TOFU         |
| Category visitors    | Visited a collection/category page | MOFU         |
| Product viewers      | Triggered ViewContent              | MOFU         |
| Add-to-cart users    | Triggered AddToCart                | BOFU         |
| Checkout initiators  | Triggered InitiateCheckout         | BOFU         |
| Purchasers           | Triggered Purchase                 | Customer     |

**Example: Product viewers in the last 14 days**

Go to:

Ads Manager → Audiences → Create audience → Custom Audience → Website.

Configure:

- Source: Your Meta Pixel.
- Include: People who triggered ViewContent.
- Retention: 14 days.
- Exclude: People who triggered Purchase, if creating a non-purchaser audience.

Name:

`CA_Website_ProductView_14D_NoPurchase`

Here, 14D means 14 days.

### **Important: Audience retention**

Retention is a rolling window, not a permanent membership.

Suppose you create an audience with 14-day retention.

- Rahul views a T-shirt today.
- He enters the audience.
- After 14 days, if he has not viewed another qualifying product, he leaves the audience.
- If he views another qualifying product, his membership can continue based on that newer event.

Meta's website Custom Audience setup supports event and URL rules, retention windows and inclusion/exclusion conditions. Website audiences begin populating from the time they are created; they don't backfill historical visits from before creation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://z-p4-lookaside.fbsbx.com\&sz=32)

Meta Business Help Center



## **3.2 Product viewers**

This is more specific than general website visitors.

Imagine Rahul visits your website and views:

`laneandlife.com/products/phoenix-oversized-tshirt`

He doesn't add it to his cart.

You want to show him the same product again.

### **How to create the audience**

Go to:

Audiences → Create Custom Audience → Website.

Configure:

| Setting   | Value                           |
| --------- | ------------------------------- |
| Source    | Meta Pixel                      |
| Event     | ViewContent                     |
| Retention | 14 days                         |
| Exclude   | Purchase                        |
| Name      | `CA_ProductView_14D_NoPurchase` |

### **What advertisement should you show?**

[Phoenix Oversized T-Shirt | "From the Ashes We Rise" Graphic Tee  – The Arc Lane](https://images.openai.com/static-rsc-4/qcumcerVV4ZTuctBlQ_AZwpkJvRivhwpNX2DxSurHZPfbycomYZqJJj3MMl2XFbhYJ11V3R9rKudfUx9CSVBnbO262tXabTdBT0JOjzdKnUSuBd20BTB6EK2BECxzS0pqKDqlOkQo0Xib2pxx3qQifH-KVtlP6daNChc4T2HHMc?purpose=inline)

**Previously viewed product**

Show the same T-shirt.

[Are Washed & Tie-Dye T-Shirts Still in Style in 2026? | MARK FAST Men’](https://images.openai.com/static-rsc-4/tABI7T4bFsywzMJiR5juIgAnya4bkLxi_ZkitHv8L6hwkl3BGjqJSksC6P9SVEC4aDBe7yP2_ndMskLQ91lfBLi295CSC5_fDAzj97kZa4H4VGHz7WZCDVQ7tZPwjyK_RolPt_Hz4pCTz8AfR-P_tbuPoG8TLHIjW0v8guhKqdU?purpose=inline)

**Product in real life**

Show how it looks when worn.

Example advertising message:

"Still exploring your favourite style? Take another look at our Phoenix Oversized T-shirt."

The idea is to continue the customer's product discovery journey.

## **3.3 Add-to-cart users**

High-intent audience

Imagine Rahul adds a T-shirt to his cart but leaves without purchasing.

This is a strong retargeting opportunity.

### **How does Rahul enter this audience?**

1. Rahul visits your website.
2. He views a T-shirt.
3. He selects a size.
4. He clicks Add to Cart.
5. Your website triggers the AddToCart event.
6. Meta receives the event.
7. Rahul becomes eligible for the corresponding Custom Audience if matching and audience conditions permit.

### **Audience configuration**

| Setting   | Value                        |
| --------- | ---------------------------- |
| Source    | Website Pixel                |
| Event     | AddToCart                    |
| Retention | 7 days                       |
| Exclusion | Purchase                     |
| Name      | `CA_AddToCart_7D_NoPurchase` |

### **What advertisement should you show?**

- Product reminder.
- Customer testimonials.
- Delivery and return information.
- Size availability.
- Product demonstration.

Example:

"Your favourite T-shirt is waiting. Complete your order today."

**Should you immediately offer a discount?**

Not necessarily.

First test product benefits, reviews, shipping information and purchase reassurance. Discounts reduce your margins and should be used only when the economics justify them.

## **3.4 Checkout initiators**

Very high purchase intent

This audience includes people who started the checkout process but did not complete a purchase.

Example:

Rahul:

- Adds T-shirt to cart.
- Clicks Checkout.
- Enters his delivery details.
- Leaves before completing payment.

Your website triggers:

`InitiateCheckout`

You create a Custom Audience from this event.

| Setting   | Value                       |
| --------- | --------------------------- |
| Source    | Pixel                       |
| Event     | InitiateCheckout            |
| Retention | 7 days                      |
| Exclusion | Purchase                    |
| Name      | `CA_Checkout_7D_NoPurchase` |

### **Advertisement strategy**

At this stage, Rahul already knows the product.

He doesn't need another advertisement introducing your brand.

He needs help completing the transaction.

Possible creatives:

- Payment options.
- Delivery information.
- Return policy.
- Customer reviews.
- Genuine limited-time offers, if applicable.

Example:

"Complete your Lane&Life order. Secure checkout and convenient payment options available."

## **3.5 Facebook Page engagement**

You can retarget people who interacted with your Facebook Page.

This includes eligible Page-related interactions such as:

- People who engaged with your Page.
- People who visited your Page.
- People who engaged with your posts or advertisements.
- Other engagement categories available in the audience builder.

### **Example**

You publish an organic Facebook post showing your new T-shirt collection.

People:

- Like the post.
- Comment on it.
- Share it.
- Visit the Page.

You can build a Custom Audience from eligible Facebook Page engagement.

### **Audience configuration**

Go to:

Audiences → Create Custom Audience → Facebook Page.

Select:

- Your Lane&Life Facebook Page.
- The engagement category.
- Retention period, for example 30 days.

Name:

`CA_FB_PageEngagers_30D`

### **Workflow**

```mermaid
flowchart TD
    A[Publish Facebook Content] --> B[People See Content]
    B --> C[Like, Comment, Share or Visit]
    C --> D[Facebook Page Engagement Data]
    D --> E[Create Custom Audience]
    E --> F[Retarget on Facebook and Instagram]
    F --> G[Product Advertisement]
```

This is useful even when you haven't collected website visitor data.

## **3.6 Instagram account engagement**

Essential for Instagram-first brands

Imagine you publish an Instagram Reel demonstrating your latest oversized T-shirt.

A person:

- Visits your profile.
- Likes your Reel.
- Comments.
- Saves your post.
- Sends a message.
- Interacts with your Instagram content.

You can create an Instagram engagement Custom Audience from eligible interactions.

### **Audience configuration**

Go to:

Ads Manager → Audiences → Create Custom Audience → Instagram Account.

Select:

- Your connected Instagram professional account.
- People who engaged with your account, or a more specific available engagement category.
- Retention: 30 days.
- Name: `CA_Instagram_Engagers_30D`.

You can create separate audiences for different engagement types if the available options support them.

### **Why is this valuable?**

Someone who saves a product demonstration may have more interest than someone who merely saw your advertisement.

You can therefore create different creative strategies for:

- All Instagram engagers.
- People who visited your profile.
- People who interacted with specific content.
- People who messaged your account.

The exact interaction choices depend on the options shown in your account's audience builder.

## **3.7 Video viewers**

Useful for organic and paid videos

You can retarget people who watched your Facebook or Instagram videos.

This is important because video engagement doesn't necessarily require a website visit.

Imagine you publish a 30-second UGC video.

A person watches it but doesn't visit your website.

You can still build an audience based on their eligible video engagement.

### **Current video audience options**

Meta's video engagement audience options changed in October 2026.

The current options described in Meta's Help Center are:&#x20;

[image](https://www.google.com/s2/favicons?domain=https://z-p4-lookaside.fbsbx.com\&sz=32)

Meta Business Help Center



| Audience                     | Video engagement requirement                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| All video viewers            | At least 3 seconds                                                                          |
| Engaged video viewers        | At least 10 seconds, including qualifying longer views such as ThruPlay and 25%, 50% or 75% |
| Highly engaged video viewers | At least 50%, including 75% or 95%                                                          |

You select one engagement option for each video engagement Custom Audience.

### **Example**

You run a 30-second video.

Create:

`CA_Video_Engaged_30D`

Select:

- Videos: Your Lane&Life UGC video.
- Engagement: Engaged video viewers.
- Retention: 30 days.

### **Retargeting strategy**

Someone who watched 3 seconds may need another brand introduction.

Someone who watched at least half of your video may be ready for product consideration.

You can therefore use different messages for different engagement levels.

```mermaid
flowchart TD
    A[Publish UGC Video] --> B[User Watches Video]
    B --> C{Viewing Behaviour}
    C -->|3 seconds or more| D[All Video Viewers]
    C -->|10 seconds or more| E[Engaged Video Viewers]
    C -->|50 percent or more| F[Highly Engaged Viewers]
    D --> G[Brand Introduction]
    E --> H[Product Education]
    F --> I[Product Offer or Website Visit]
```
A qualification: the categories overlap by definition. A highly engaged viewer also satisfies the lower-duration thresholds. Treat them as separate targeting segments only when you configure appropriate exclusions.

## **3.8 Lead form openers and incomplete submissions**

This is especially useful for businesses generating leads through Meta Instant Forms.

Imagine you advertise a digital marketing course.

A person:

1. Sees your advertisement.
2. Clicks Sign Up.
3. Opens your instant form.
4. Reads the questions.
5. Closes the form without submitting.

You can retarget people who opened the form but did not submit it.

### **Audience configuration**

Go to:

Audiences → Create Custom Audience → Lead Form.

Select:

| Setting         | Value                               |
| --------------- | ----------------------------------- |
| Facebook Page   | Your business Page                  |
| Lead form       | Your selected course form           |
| Engagement type | People who opened but didn't submit |
| Retention       | 30 days                             |
| Name            | `CA_LeadForm_Open_NoSubmit_30D`     |

Meta also provides lead form engagement audiences for other form interactions, including people who opened and submitted forms.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://z-p4-lookaside.fbsbx.com\&sz=32)

Meta Business Help Center



### **Advertisement strategy**

Show:

- Course syllabus.
- Student testimonials.
- Career outcomes, with substantiated claims.
- Course duration.
- Pricing and payment options.

Your message should answer the questions that may have prevented form submission.

## **3.9 Previous customers and customer lists**

Useful for repeat purchases

This source works differently from website or video engagement.

You already have customer information in your business database.

For example:

| Customer | Email              | Phone          | Purchase |
| -------- | ------------------ | -------------- | -------- |
| Rahul    | rahul\@example.com | Contact number | T-shirt  |
| Amit     | amit\@example.com  | Contact number | Hoodie   |
| Priya    | priya\@example.com | Contact number | T-shirt  |

You can use eligible customer information to create a Customer List Custom Audience.

### **How does Meta match customer records?**

1. You prepare your customer data.
2. You upload it through the Custom Audience creation process.
3. Identifiers are normalized and hashed as required.
4. Meta compares the supplied identifiers with its account information.
5. Eligible matches can be added to the audience.

Meta's customer-list documentation describes matching identifiers such as email addresses, phone numbers and other supported fields. Advertisers are responsible for having the necessary rights and permissions to use the data.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.facebook.com\&sz=32)

developers.facebook.com+1



### **Customer-list audience examples**

You can create different audiences from your CRM:

| Audience                                 | Purpose                             |
| ---------------------------------------- | ----------------------------------- |
| All customers                            | General customer retention          |
| Recent customers                         | Cross-selling                       |
| Repeat customers                         | Loyalty and new collection launches |
| High-value customers                     | Premium product offers              |
| Customers who bought T-shirts            | Promote complementary products      |
| Customers who haven't purchased recently | Win-back campaign                   |

Example audience:

`CA_Customers_Tshirt_Buyers_180D`

### **What advertisement should you show?**

If someone purchased an oversized T-shirt:

- Promote matching accessories.
- Introduce new collections.
- Offer complementary products.
- Invite them to a loyalty program, if one exists.

Do not show them an advertisement telling them to purchase the exact product they have already bought unless there is a legitimate reason, such as another colour or an additional item.

## **3.10 App activity**

If your business has a mobile application, you can create Custom Audiences based on app activity.

Examples:

- People who installed the app.
- People who opened the app.
- People who registered.
- People who viewed a product.
- People who added products to the cart.
- People who purchased.

You need appropriate app measurement integration, such as the Meta SDK or an eligible supported integration.

### **Example workflow**

```mermaid
flowchart TD
    A[User Installs Lane&Life App] --> B[App SDK Records Activity]
    B --> C[Views Product]
    C --> D[Add to Cart]
    D --> E[Leaves App]
    E --> F[App Activity Custom Audience]
    F --> G[Retargeting Campaign]
    G --> H[User Returns and Purchases]
```

This is particularly valuable for businesses where most purchases happen inside a mobile application.

Meta describes app SDK-based retargeting for actions such as adding items to a basket without completing a purchase.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://business-auth.facebook.com\&sz=32)

Meta for Business+1



## **3.11 Additional audience sources**

There are several other useful sources worth knowing.

| Source                      | What you can retarget                                        | Typical use              |
| --------------------------- | ------------------------------------------------------------ | ------------------------ |
| Instagram messages          | People who messaged your business                            | Enquiry follow-up        |
| Facebook event engagement   | People who interacted with eligible events                   | Event reminders          |
| Instant Experience          | People who opened or interacted with an Instant Experience   | Product consideration    |
| Facebook/Instagram shopping | People who interacted with eligible shop/product experiences | Product retargeting      |
| Offline activity            | Eligible customers or actions uploaded from offline systems  | Store customer follow-up |
| CRM integrations            | Qualified leads and customer segments                        | Sales follow-up          |

Meta's shopping Custom Audiences include eligible commerce interactions, and its retargeting tools can use catalogue-based activity to show relevant products.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en-gb.facebook.com\&sz=32)

Meta for Business+1



# **4. Complete audience source reference**

Here is the consolidated list to use when planning your audience infrastructure.

| Source            | Example audience         | Funnel stage   |
| ----------------- | ------------------------ | -------------- |
| Website           | All visitors             | TOFU           |
| Website           | Homepage visitors        | TOFU           |
| Website           | Category visitors        | MOFU           |
| Website           | Product viewers          | MOFU           |
| Website           | AddToCart                | BOFU           |
| Website           | InitiateCheckout         | BOFU           |
| Website           | Purchase                 | Customer       |
| Facebook Page     | Page engagers            | TOFU           |
| Instagram account | Profile/content engagers | TOFU           |
| Video             | 3-second viewers         | TOFU           |
| Video             | 10-second viewers        | MOFU           |
| Video             | 50%+ viewers             | MOFU           |
| Lead forms        | Opened, not submitted    | MOFU           |
| Lead forms        | Submitted                | Lead nurturing |
| Customer lists    | Existing customers       | Retention      |
| App activity      | Product viewers          | MOFU           |
| App activity      | Add-to-cart users        | BOFU           |
| App activity      | Purchasers               | Retention      |
| Shopping activity | Product/shop engagers    | MOFU           |
| Offline activity  | Previous buyers          | Retention      |

Remember: a single person can belong to several audiences simultaneously. That is why exclusions and audience prioritization are so important.

# **5. How Meta identifies users and adds them to Custom Audiences**

This is an important technical concept.

You might be wondering:

"If someone visits my website without logging into my website, how does Meta know that this person is the same person who uses Instagram?"

Let's understand.

## **5.1 Website identification using Meta Pixel**

Imagine Rahul is logged into Instagram on his phone.

He clicks an advertisement and visits your website.

Your website has Meta Pixel installed.

The Pixel sends eligible website events to Meta.

Meta may be able to associate the event with an eligible Meta account using available matching signals.

These signals can include:

- Browser identifiers and cookies.
- Available account/session matching.
- Advanced Matching information, when configured and permitted.
- Other eligible event information.

However, Pixel does not magically identify every website visitor.

Some visitors won't be matched because of browser restrictions, consent choices, unavailable identifiers, blocked scripts or other technical limitations.

### **Example**

**Rahul's journey**

[Instagram Search & Explore: How Do I Search on Instagram?](https://images.openai.com/static-rsc-4/Vj8xvtvj-Mg8ozEfs3e5z9004LRNWmAmYcdGe-D6KedonVwbyyyfyVmknkua1vlvo9F8HNqKX1dxexyJdXjeYjtDFa0q-2S-Dqp1HkiKSAcCZuSp5qm0QYntxGYUaHeutDkiVHPFHNiuOpLroRFK4f5Q5sWZ7HAecdtdQXJEtJs?purpose=inline)

**Step 1. Instagram**

Rahul sees your Lane&Life advertisement.

[Rise of AI shopping ‘agents’ set to transform online shopping – The Irish Times](https://images.openai.com/static-rsc-4/5hOcsumCqRnEFLzj0RJb9m_1EETA8EVJcIq1UYSCziIGqkO59iaLeiHQbTEUFjp1h-zrB9Tpf_ZcT7K1nY51U5a4q5m9YGFnCBhP-DBpF_tPCipWSTjjaEkjgy7eGb_py_X-r8oTKi1nFDhAWqswfo4xzeCYCR9oS0K2TBVHHdI?purpose=inline)

**Step 2. Website**

Rahul visits the product page. Pixel sends a ViewContent event.

[What’s new at Supermetrics in February 2024](https://images.openai.com/static-rsc-4/xyMLJxC9CHAuSTkBGR93WFcrYJZAmr2nPwdbe7b9jqdh9WZEFxBAzRzlzeaVwIGhh2cttQNRg6AdFQ9uVTLm1EH4QFATpthjs4AUlisKHsOPtVB5yqoeNdWMdTwkJYszs49B2_iFCUeCNsMcXM6OfTODanuDk9DvtKcCC05mmII?purpose=inline)

**Step 3. Matching**

Meta processes available matching information and may associate the event with Rahul's eligible Meta account.

[SNS動画広告のメリットと事例10選！成功のポイントも紹介 | 動画幹事](https://images.openai.com/static-rsc-4/MuszcGyU5RgwkXVutSmcx62EZ1UYGPK-JZnw1Xs0RBm_ArXY7gLVgjPi70HupNXuv73RM-mrqcavJG-WqLXv1IbKNF7j7gsA2uahHSvbvUMO4qr3pIwo5x7RsEvdYVY-r72xVmjPgs_1dTBE_qqOy8wMLejrvgvkmAgX8hlgz5o?purpose=inline)

**Step 4. Retargeting**

If matched and eligible, Rahul can receive your product retargeting advertisement.

## **5.2 Meta Pixel vs Conversions API**

These are two important ways of sending website event data to Meta.

| Meta Pixel                                   | Conversions API                                     |
| -------------------------------------------- | --------------------------------------------------- |
| Browser-side integration                     | Server-side integration                             |
| Runs in the user's browser                   | Sends events from your server or supported partner  |
| Can be affected by browser restrictions      | Can improve event coverage                          |
| Can send page and commerce events            | Can send the same types of eligible business events |
| Useful for website audiences and measurement | Useful for measurement and matching                 |

**Recommended e-commerce tracking architecture**

**Customer action on website**

Example: Add to Cart

**Meta Pixel**

Browser event

**Conversions API**

Server event

**Meta Events Manager**

Event processing and deduplication

**Available measurement and audience signals**

If both Pixel and CAPI send the same event, configure event deduplication correctly using the same event ID for the corresponding event.

Otherwise, you risk duplicate event reporting.

Conversions API can improve event coverage and matching, but it does not guarantee that every website visitor can be identified or added to a Custom Audience.

Meta recommends using Pixel and Conversions API together where appropriate.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://eventsmanager.facebook.com\&sz=32)

Meta for Business+1



**Privacy note:** Configure consent, data handling and customer-list usage in accordance with applicable privacy requirements. Hashing identifiers is a security measure, not a substitute for permission or a lawful basis to use the data.

# **6. How to create Custom Audiences in Ads Manager**

Let's make the process practical.

You will use the Audiences section in Meta Ads Manager.

[Facebook Audience Overlap Explained + Ways to Avoid It](https://images.openai.com/static-rsc-4/Hi8JkQknYVFgOWUe0U2mEYTpe605cm2mhH1FLA6hAl7t1BKpBWzv8p_tdlfZjnzdHPWZPFsB4sMt3_WZLVNhXiKEHhc6_Sqn_Dx052qAMGu4OGK2VYbDO6S_srOxkUe8dEgj8AU_PKxDVADNM5vzJo9rPE4ZItpMj9AxU1PuTIk?purpose=inline)

[semrush.com](https://www.semrush.com/blog/facebook-audience-overlap/?utm_source=chatgpt.com)

### **Step 1: Open Audiences**

Navigate to:

Ads Manager → All Tools → Audiences.

### **Step 2: Create an audience**

Click:

Create audience → Custom Audience.

### **Step 3: Select your data source**

You will see the available source categories, depending on your account and integrations.

For example:

- Website.
- Customer list.
- App activity.
- Instagram account.
- Facebook Page.
- Video.
- Lead form.
- Other eligible Meta engagement sources.

### **Step 4: Configure audience conditions**

For example, select Website.

Then configure:

| Field     | Selection                  |
| --------- | -------------------------- |
| Source    | Lane&Life Pixel            |
| Include   | AddToCart                  |
| Retention | 7 days                     |
| Exclude   | Purchase                   |
| Name      | CA_AddToCart_7D_NoPurchase |

### **Step 5: Create and monitor**

Click Create Audience.

Your audience will begin populating with eligible matching people.

The exact options, labels and retention limits can vary by source and account. Some audience sources require a connected Page, Pixel, app or other eligible asset.

## **6.1 Recommended audience naming convention**

Use a consistent naming structure.

`CA_SOURCE_ACTION_RETENTION_CONDITION`

Examples:

```
CA_WEB_AllVisitors_30D
CA_WEB_ProductView_14D_NoPurchase
CA_WEB_AddToCart_7D_NoPurchase
CA_WEB_Checkout_7D_NoPurchase
CA_WEB_Purchasers_180D
CA_IG_Engagers_30D
CA_FB_PageEngagers_30D
CA_VIDEO_Engaged_30D
CA_LEAD_OpenNoSubmit_30D
CA_CRM_RepeatCustomers
```

This becomes extremely useful when you have 30–50 different audiences.

# **7. Practical retargeting campaigns: Campaign → Ad Set → Ad**

Now let's configure actual campaigns.

We'll use Lane&Life as our example and assume:

- E-commerce website is operational.
- Pixel and CAPI are configured.
- Purchase and other standard events are working.
- Instagram and Facebook accounts are connected.
- Product catalogue is available where needed.
- The advertising account is eligible to run these campaigns.

One important principle:

**The campaign objective is selected according to the action you want to generate, not according to the audience source.**

For example, product viewers, cart abandoners and checkout abandoners can all be targeted using a Sales campaign if your desired outcome is a purchase.

## **Scenario 1: Retarget Instagram and video engagers**

TOFU → MOFU

**Business situation**

You've published 10 Reels showing your clothing collection.

Some people watched the videos, liked them, saved them and visited your profile.

But many haven't visited your website.

You want to bring these people to your website.

### **Audience creation**

Create two Custom Audiences:

| Audience           | Configuration                                             |
| ------------------ | --------------------------------------------------------- |
| Instagram engagers | Instagram account → eligible account engagement → 30 days |
| Video engagers     | Video → Engaged video viewers → 30 days                   |

For the first campaign, you can combine both audiences.

Exclude:

- Existing purchasers, if your goal is new-customer acquisition.
- Existing qualified customers if they are already being handled by a separate retention campaign.

### **Campaign configuration**

| Setting         | Configuration                       |
| --------------- | ----------------------------------- |
| Campaign name   | `RT_Instagram_Video_Engagers`       |
| Buying type     | Auction                             |
| Objective       | Traffic                             |
| Budget strategy | Ad set budget for a controlled test |
| Daily budget    | ₹300–₹500                           |
| Bid strategy    | Highest volume                      |
| A/B test        | Optional                            |

### **Ad Set configuration**

| Setting             | Configuration                                                   |
| ------------------- | --------------------------------------------------------------- |
| Ad set name         | `RT_IG_Video_30D`                                               |
| Conversion location | Website                                                         |
| Performance goal    | Maximize landing page views                                     |
| Include             | Instagram engagers + video engagers                             |
| Exclude             | Purchasers                                                      |
| Location            | India, where relevant                                           |
| Placements          | Advantage+ placements                                           |
| Schedule            | All day                                                         |
| Audience mode       | Original audience options for strict inclusion, where available |

### **Ad configuration**

Use a product discovery creative.

[Tee-Verse | Premium Oversized Graphic T-Shirts & Streetwear India](https://images.openai.com/static-rsc-4/OVbg1cIKYU8bsRYuvjOzgXIecyLxLe6qKfEQyNK1mvtu__hYLfNJkwYIQPWc8vvuA5_w2z8A5LBMVPGFSNVvrlszk3YKRJgVnfhFP0S4qIg5Wa_rs7hrOmY20h80TohcC4znzCPWAN1KOQXXcQO3OF9Zr3Ib9Qol-wchCxM7AzM?purpose=inline)

[tee-verse.com](https://www.tee-verse.com/?utm_source=chatgpt.com)

| Setting      | Configuration                                                        |
| ------------ | -------------------------------------------------------------------- |
| Format       | Single video                                                         |
| Primary text | Loved our latest collection? Explore our oversized graphic T-shirts. |
| Headline     | Explore the Collection                                               |
| CTA          | Shop Now or Learn More                                               |
| Destination  | T-shirt collection page                                              |
| Tracking     | UTM parameters                                                       |

### **Expected result**

You are moving people from social engagement to website product discovery.

Measure:

- Landing page views.
- Cost per landing page view.
- Website visitors generated.
- Product views after the click.

If someone views a product, they can enter your product-viewer audience for a later campaign.

## **Scenario 2: Retarget product viewers**

MOFU

**Business situation**

Someone has visited your website and viewed a particular T-shirt but didn't add it to their cart.

You want to bring them back.

### **Audience**

Create:

`CA_WEB_ProductView_14D_NoPurchase`

Rules:

- Include: ViewContent.
- Retention: 14 days.
- Exclude: Purchase.

### **Campaign configuration**

| Setting         | Configuration        |
| --------------- | -------------------- |
| Campaign name   | `RT_Product_Viewers` |
| Objective       | Sales                |
| Budget strategy | Ad set budget        |
| Daily budget    | ₹300–₹500            |
| Bid strategy    | Highest volume       |
| A/B test        | Optional             |

### **Ad Set configuration**

| Setting             | Configuration                                                            |
| ------------------- | ------------------------------------------------------------------------ |
| Ad set name         | `RT_ProductView_14D`                                                     |
| Conversion location | Website                                                                  |
| Performance goal    | Maximize number of conversions                                           |
| Conversion event    | Purchase                                                                 |
| Include             | Product viewers 14D                                                      |
| Exclude             | AddToCart 7D, purchasers 180D, if separate campaigns handle those groups |
| Placements          | Advantage+ placements                                                    |
| Schedule            | All day                                                                  |

### **Ad configuration**

Use:

- The same product.
- Product close-ups.
- Lifestyle photographs.
- Customer reviews.
- Product specifications.

[FIRE ELEMENT COLLECTION – Omnithreads.life](https://images.openai.com/static-rsc-4/9Y4AKnazrmM4pajn3PcpH1M0CRlN-VRbaFH1Dyo7KDhI1jrIZQHRWvu-2WzcGHhYeFHFyZNqFbkk4fiXt0fKA9fGrOf8zaD8d4RawjtQik6Xz779-zq0jPjcXkU_UcURRm0dYlbO9q2XGFabyGgWIVYCOu8akhAl41AboV146Ug?purpose=inline)

[omnithreads.life](https://www.omnithreads.life/collections/fire?utm_source=chatgpt.com)

Example copy:

"Still deciding? Discover the details, fit and comfort of our Phoenix Oversized T-shirt."

CTA: Shop Now.

### **Expected result**

People who previously viewed products are encouraged to return and make a purchase.

## **Scenario 3: Retarget Add-to-Cart users**

BOFU

**Business situation**

A customer has already selected a product and added it to their cart.

But they haven't purchased.

This is a high-priority retargeting group.

### **Audience creation**

`CA_WEB_AddToCart_7D_NoPurchase`

Rules:

- Include: AddToCart.
- Retention: 7 days.
- Exclude: Purchase.

### **Campaign configuration**

| Setting         | Configuration     |
| --------------- | ----------------- |
| Campaign name   | `RT_AddToCart_7D` |
| Objective       | Sales             |
| Buying type     | Auction           |
| Budget strategy | Ad set budget     |
| Daily budget    | ₹300–₹500         |
| Bid strategy    | Highest volume    |

### **Ad Set configuration**

| Setting             | Configuration         |
| ------------------- | --------------------- |
| Name                | `RT_ATC_7D`           |
| Conversion location | Website               |
| Performance goal    | Maximize conversions  |
| Conversion event    | Purchase              |
| Include             | AddToCart 7D          |
| Exclude             | Purchasers 180D       |
| Placements          | Advantage+ placements |
| Schedule            | All day               |

If you have enough audience volume, create separate segments for:

- Add-to-cart users from the last 1–3 days.
- Add-to-cart users from the last 4–7 days.

These segments can receive different messages.

### **Ad configuration**

[Streetwear Digital Designs for Clothing Brands | Nuance Design Lab  – NuanceDesignLab](https://images.openai.com/static-rsc-4/H6eqktTJQsdnQ1AAz2pZQaWqo--K51SapNMOjToXwa8r9tYCe4mC2ZuAOk5IwzGomLaFFAOqwniHdSH8otVy9gdACiBtI4TJcgxDADMIRdak3ZcXlHczJeXwBW3mAOyv2A5HSaOJJEknHOLKw3KaCkt5uNNfwa5XI9uTHDvnqGc?purpose=inline)

[nuancedesignlab.com](https://nuancedesignlab.com/?utm_source=chatgpt.com)

Example:

"Your selected style is waiting. Return to Lane&Life and complete your order."

CTA: Shop Now.

You can also test:

- Product reviews.
- Shipping reassurance.
- Return policy.
- Product availability.
- A legitimate purchase incentive.

### **Expected result**

Bring potential customers back to complete their purchases.

## **Scenario 4: Retarget checkout abandoners**

Highest-priority purchase intent

**Business situation**

A person has started checkout.

They may have entered delivery details but left before completing payment.

You want to recover the purchase.

### **Audience**

`CA_WEB_Checkout_7D_NoPurchase`

Rules:

- Include: InitiateCheckout.
- Retention: 7 days.
- Exclude: Purchase.

### **Campaign configuration**

| Setting         | Configuration            |
| --------------- | ------------------------ |
| Campaign name   | `RT_Checkout_Abandoners` |
| Objective       | Sales                    |
| Budget strategy | Ad set budget            |
| Daily budget    | ₹300–₹500                |
| Bid strategy    | Highest volume           |

### **Ad Set configuration**

| Setting             | Configuration          |
| ------------------- | ---------------------- |
| Conversion location | Website                |
| Performance goal    | Maximize conversions   |
| Conversion event    | Purchase               |
| Include             | Checkout initiators 7D |
| Exclude             | Purchasers 180D        |
| Placements          | Advantage+ placements  |
| Schedule            | All day                |

### **Ad configuration**

Use creative that removes purchase friction.

Examples:

- "Complete your order."
- "Need help with checkout?"
- "Multiple payment options available."
- "Check delivery and return information."

CTA: Shop Now.

### **Expected result**

Customers return to your checkout page and complete the purchase.

**Important:** If you use dynamic product retargeting, ensure your product catalogue IDs correctly match the product IDs sent by the Pixel/CAPI events.

## **Scenario 5: Retarget lead form openers**

Lead nurturing

**Business situation**

You run an advertisement for a digital marketing course.

People open your instant form but don't submit it.

You want them to reconsider.

### **Campaign configuration**

| Setting         | Configuration         |
| --------------- | --------------------- |
| Campaign name   | `RT_LeadForm_Openers` |
| Objective       | Leads                 |
| Buying type     | Auction               |
| Budget strategy | Ad set budget         |
| Daily budget    | ₹300                  |
| Bid strategy    | Highest volume        |

### **Ad Set configuration**

| Setting             | Configuration                                             |
| ------------------- | --------------------------------------------------------- |
| Conversion location | Instant Forms or website, depending on the desired action |
| Performance goal    | Maximize leads                                            |
| Include             | Opened form but didn't submit                             |
| Exclude             | People who submitted the same form                        |
| Placements          | Advantage+ placements                                     |
| Schedule            | All day                                                   |

### **Ad configuration**

Show:

- Course curriculum.
- Actual student feedback.
- Trainer introduction.
- Course fees and duration.
- What students will learn.

CTA: Sign Up.

If you want to capture leads on your website instead, choose Website as the conversion location and use a website form with appropriate tracking.

## **Scenario 6: Retarget previous customers**

Retention and repeat purchase

**Business situation**

Someone purchased a T-shirt from Lane&Life 30 days ago.

You have a new collection.

You want to generate a second purchase.

### **Audience creation**

`CA_Customers_PastBuyers_180D`

Source: Customer list or Purchase events.

You can further segment:

- First-time customers.
- Repeat customers.
- T-shirt purchasers.
- Hoodie purchasers.
- Customers who haven't purchased recently.

### **Campaign configuration**

| Setting         | Configuration           |
| --------------- | ----------------------- |
| Campaign name   | `RT_Existing_Customers` |
| Objective       | Sales                   |
| Budget strategy | Ad set budget           |
| Daily budget    | ₹300–₹500               |
| Bid strategy    | Highest volume          |

### **Ad Set configuration**

| Setting             | Configuration                                                      |
| ------------------- | ------------------------------------------------------------------ |
| Conversion location | Website                                                            |
| Performance goal    | Maximize conversions                                               |
| Conversion event    | Purchase                                                           |
| Include             | Previous purchasers                                                |
| Exclude             | Very recent purchasers, if testing a separate post-purchase window |
| Placements          | Advantage+ placements                                              |
| Schedule            | All day                                                            |

### **Ad configuration**

[Clothing Photography - CIMED X OVERCOME COLLAB :: Behance](https://images.openai.com/static-rsc-4/MQuHfLjvLnKupph2kADjpsNyip1acG52o-b5w7I8OMVx5hGmQ7hzAH3XdNo2xSFn-UXowGcqOhpsoRwPBK4l16_o2xRFDuedJcrtkIN5ehWVNYPzkOlheePIRxQ_abeKGVB0zkHrBK5RPiOub4wM4Ojpac88FqmG8o9X2Ibiu1I?purpose=inline)

[behance.net](https://www.behance.net/gallery/123322087/Clothing-Photography-CIMED-X-OVERCOME-COLLAB?utm_source=chatgpt.com)

Show:

- New collection.
- Complementary products.
- New colours.
- Matching accessories.
- Loyalty benefits.

Example:

"Already part of Lane&Life? Explore our latest collection, designed to complement your everyday style."

CTA: Shop Now.

### **Expected result**

Generate repeat purchases, improve customer lifetime value and increase revenue from existing customers.

# **8. Complete funnel audience map – How users move between audiences**

Now let's connect all the audience sources into one complete customer journey.

This is the most important diagram in this guide.

Imagine 100,000 people encounter Lane&Life for the first time.

They will not all purchase immediately.

Some will watch videos, some will engage with Instagram, some will visit your website, and others will add products to their cart.

Your job is to create relevant audiences at each stage and move people towards the next action.

## **8.1 Complete audience transition map**

```mermaid
flowchart TD
    A["100,000 Potential Customers"] --> B["TOFU: Discovery"]

    B --> C["Video Viewers"]
    B --> D["Instagram Engagers"]
    B --> E["Facebook Page Engagers"]
    B --> F["Ad Engagers"]

    C --> G["MOFU: Consideration"]
    D --> G
    E --> G
    F --> G

    G --> H["Website Visitors"]
    G --> I["Category Visitors"]
    G --> J["Product Viewers"]
    G --> K["Lead Form Openers"]
    G --> L["Shop Engagers"]

    H --> M["BOFU: Purchase Intent"]
    I --> M
    J --> M

    M --> N["Add to Cart"]
    M --> O["Initiate Checkout"]
    K --> P["Lead Submission"]

    N --> Q["Purchase"]
    O --> Q
    P --> R["Qualified Lead"]

    Q --> S["CUSTOMER"]
    S --> T["Repeat Purchase Campaign"]
    S --> U["Cross-sell and Upsell"]

    style B fill:#DCEBFF,stroke:#4686CC,color:#174A7E
    style G fill:#EDE3FF,stroke:#9472C8,color:#51317C
    style M fill:#DDF3E4,stroke:#52A77A,color:#175C39
    style Q fill:#C9EBD5,stroke:#32945C,color:#124E2E
```


This is a conceptual funnel. People can skip stages, enter through different channels, or move backwards and forwards.

For example, someone can purchase directly after seeing an Instagram advertisement without ever becoming a video-viewer audience.

## **8.2 Which audiences should be targeted at each stage?**

| Stage    | Include these audiences                                                | Advertisement objective            |
| -------- | ---------------------------------------------------------------------- | ---------------------------------- |
| TOFU     | Video viewers, Page engagers, Instagram engagers                       | Discovery or traffic               |
| MOFU     | Website visitors, category viewers, product viewers, lead form openers | Product consideration              |
| BOFU     | Add-to-cart, checkout initiators, qualified leads                      | Purchases or lead conversion       |
| Customer | Previous purchasers                                                    | Repeat purchases and cross-selling |

## **8.3 Which audiences should be excluded?**

This is where professional retargeting becomes interesting.

Suppose Rahul has:

- Watched your video.
- Engaged with Instagram.
- Visited your website.
- Viewed a product.
- Added it to cart.
- Completed checkout.

He now belongs to several historical audience groups.

If you don't configure exclusions, you might show him:

1. A brand-discovery advertisement.
2. A product-viewer advertisement.
3. An abandoned-cart advertisement.
4. A purchase advertisement.

Some of these messages may be irrelevant after his purchase.

You need to prioritize his current customer state.

### **Recommended exclusion structure**

| Campaign               | Include                           | Exclude                                                  |
| ---------------------- | --------------------------------- | -------------------------------------------------------- |
| TOFU retargeting       | Video viewers and social engagers | Recent purchasers                                        |
| MOFU retargeting       | Website and product viewers       | Add-to-cart users, checkout initiators, purchasers       |
| BOFU cart recovery     | Add-to-cart users                 | Checkout initiators, purchasers                          |
| BOFU checkout recovery | Checkout initiators               | Purchasers                                               |
| Lead recovery          | Form openers, not submitted       | Form submitters                                          |
| Customer retention     | Previous purchasers               | Recent purchasers, if not yet eligible for another offer |

These exclusions are a starting segmentation strategy, not a requirement to exclude every audience in every campaign.

For example, excluding all website visitors from your TOFU campaign would defeat its purpose if you are specifically retargeting website visitors.

## **8.4 Audience priority system**

I recommend this priority order for an e-commerce purchase funnel:

**Priority 1 – Checkout initiators**

Highest

Message: Complete your order.

**Priority 2 – Add-to-cart users**

High

Message: Your selected product is waiting.

**Priority 3 – Product viewers**

Medium-high

Message: Discover product benefits and reviews.

**Priority 4 – Website visitors**

Medium

Message: Explore the collection.

**Priority 5 – Social and video engagers**

Earlier stage

Message: Discover the brand and products.

The ordering represents purchase intent, not guaranteed conversion probability. Your actual data may show different results.

## **8.5 Visual campaign and exclusion architecture**

Here is how I would organize the retargeting campaigns for Lane&Life.

```mermaid
flowchart TD
    A["All Eligible Warm Audiences"] --> B["RT 01: Social Engagement"]
    A --> C["RT 02: Product Viewers"]
    A --> D["RT 03: Add to Cart"]
    A --> E["RT 04: Checkout"]

    B --> F["Exclude Purchasers"]
    C --> G["Exclude ATC, Checkout and Purchasers"]
    D --> H["Exclude Checkout and Purchasers"]
    E --> I["Exclude Purchasers"]

    F --> J["Brand / Collection Creative"]
    G --> K["Product Demonstration / Reviews"]
    H --> L["Cart Reminder / Reassurance"]
    I --> M["Checkout Completion"]

    J --> N["Purchase"]
    K --> N
    L --> N
    M --> N

    N --> O["Customer Retention Campaign"]
```

# **9. How to prevent audience overlap professionally**

There is an important distinction between audience overlap and audience exclusion.

**Audience overlap** means the same person belongs to multiple Custom Audiences.

This is normal.

**Uncontrolled campaign overlap** means you are potentially competing against yourself or delivering multiple irrelevant messages to the same person.

This is what you want to manage.

### **Example**

Suppose your Custom Audiences contain:

| Audience            | People |
| ------------------- | ------ |
| Website visitors    | 10,000 |
| Product viewers     | 5,000  |
| Add-to-cart         | 1,500  |
| Checkout initiators | 500    |
| Purchasers          | 2,000  |

These are hypothetical audience counts.

The groups are not necessarily mutually exclusive.

The 500 checkout initiators might also be among the 1,500 cart users and 5,000 product viewers.

You should therefore build exclusion rules rather than simply adding up audience sizes.

### **Create mutually prioritized segments**

For a controlled test, you could define:

- Product viewers excluding cart users and checkout users.
- Cart users excluding checkout users.
- Checkout users excluding purchasers.

This produces cleaner campaign segmentation.

### **An interactive audience segmentation example**

Try selecting a user's latest action to see which campaign should take priority.

**Select the customer's latest action**

Watched a video / engaged with Instagram

Viewed a product

Added a product to cart

Started checkout

Completed purchase

Recommended campaign

## **Checkout recovery**

**Advertisement message**

Complete your order.

**Audience exclusions**

Purchasers

This is the basic logic behind a well-structured retargeting system.

# **10. What happens after clicking Publish on a retargeting campaign?**

Let's follow Rahul's journey from the moment he enters your Custom Audience until he purchases.

## **10.1 Complete delivery workflow**

```mermaid
flowchart TD
    A["Rahul views a T-shirt"] --> B["Pixel sends ViewContent"]
    B --> C["Meta processes the event"]
    C --> D{"Can Meta match Rahul?"}
    D -->|No| E["No usable matched audience membership"]
    D -->|Yes| F["Add Rahul to eligible Custom Audience"]
    F --> G["Check audience retention"]
    G --> H["Check campaign inclusion and exclusions"]
    H --> I{"Eligible for delivery?"}
    I -->|No| J["No delivery from this campaign"]
    I -->|Yes| K["Advertising opportunity"]
    K --> L["Ad auction"]
    L --> M["Advertisement delivered"]
    M --> N["Rahul clicks and returns"]
    N --> O["Completes purchase"]
    O --> P["Purchase event recorded"]
    P --> Q["Audience membership updated"]
    Q --> R["Exclude from non-purchaser campaigns"]
```

There are several important details here.

**1. Meta doesn't necessarily match every visitor.**

Your audience contains eligible matched people, not necessarily everyone who visited your website.

**2. Custom Audiences update dynamically.**

When new qualifying events occur, people can enter the corresponding audience. When their retention period expires, they leave unless they qualify again.

**3. Exclusions are checked during ad delivery eligibility.**

If Rahul has purchased and your campaign excludes purchasers, he should no longer be eligible for that campaign once the relevant audience data has updated.

**4. Retargeting isn't a guaranteed sequence.**

Meta does not promise that Rahul will see the social engagement ad first, the product ad second and the checkout ad third.

Your audience rules and campaigns determine eligibility. The auction and delivery system determine which eligible advertisement is actually shown.

## **10.2 How does Meta select which retargeting advertisement to show?**

Suppose Rahul belongs to:

- Instagram Engagers.
- Product Viewers.
- Add-to-Cart.
- Checkout Initiators.

You have four active campaigns.

Meta evaluates the available advertising opportunities and eligible ads, taking into account:

- Audience eligibility.
- Campaign and ad-set configuration.
- Budget availability.
- Bid strategy.
- Optimization goal.
- Estimated action rate.
- Ad quality.
- Placement eligibility.

Your exclusions help prevent inappropriate campaign eligibility.

However, you should not assume Meta automatically understands your desired funnel priority. Explicitly build the audience segments and exclusions.

## **10.3 Frequency: How many times should people see retargeting ads?**

This is especially important.

Imagine Rahul visits your website once.

You start showing him the same advertisement 20 times every day.

That can become annoying.

It can also waste budget and contribute to creative fatigue.

### **Understand frequency**

\\[ \text{Frequency} = \frac{\text{Impressions}}{\text{Reach}} \\]

Example:

- Reach: 1,000 people.
- Impressions: 5,000.

Frequency:

\\[ 5,000 \div 1,000 = 5 \\]

On average, each reached person saw the advertisement five times.

### **Practical monitoring guidelines**

These are testing guidelines, not Meta-prescribed frequency limits.

| Audience            | Suggested monitoring approach       |
| ------------------- | ----------------------------------- |
| Video engagers      | Watch frequency over a 7-day period |
| Product viewers     | Monitor frequency over 7 days       |
| Add-to-cart         | Monitor frequency over 3–7 days     |
| Checkout initiators | Monitor frequency over 3–7 days     |
| Previous customers  | Monitor frequency over 14–30 days   |

If frequency rises while CTR and conversion rate decline, investigate:

- Creative fatigue.
- Audience saturation.
- Poor offer relevance.
- Repeated exposure.
- Audience size.

You can manage frequency indirectly through budgets, audience size, retention windows, exclusions and creative rotation.

Some campaign types and buying arrangements offer additional frequency controls, but don't assume a universal frequency cap is available for every retargeting setup.

## **10.4 How should you allocate the retargeting budget?**

Let's assume Lane&Life has a total advertising budget of ₹3,000 per day.

You have a sufficiently large audience to support multiple retargeting segments.

An illustrative allocation could be:

Example daily retargeting budget

Illustrative ₹900 retargeting allocation within a ₹3,000 total daily advertising budget.

Add to cart

Checkout initiators

Existing customers

Product viewers

Social/video engagers

The example allocates ₹900 to retargeting and leaves ₹2,100 for other acquisition activity. It is not a recommended fixed percentage.

Why does checkout get a relatively high allocation?

Because those users have demonstrated strong purchase intent.

However, the actual budget should be based on:

- Eligible audience size.
- Expected daily reach.
- Available impressions.
- Historical cost per purchase.
- Conversion volume.
- Revenue and margin.

If your checkout audience has only 100 eligible people, assigning ₹200 per day might cause excessive frequency rather than additional sales.

A smaller audience needs a budget appropriate to its delivery capacity.

# **11. Dynamic product retargeting – An important e-commerce strategy**

So far, we've discussed showing a manually created image or video to a Custom Audience.

There is another powerful approach: **catalogue-based dynamic retargeting.**

Imagine your clothing store has 100 products.

Rahul views:

`Phoenix Oversized T-shirt`

Amit views:

`Black Graphic Hoodie`

Priya views:

`White Oversized T-shirt`

You don't want to manually create three different advertisements for each individual visitor.

You can use an eligible Meta catalogue-based Sales campaign.

## **11.1 How dynamic retargeting works**

**Product catalogue**

100 products with IDs, prices, images and availability.

**Website activity**

Pixel/CAPI events send product IDs and customer actions.

**Product matching**

Meta uses eligible product and audience information.

[Pheonix  – Luka Originals](https://images.openai.com/static-rsc-4/2PdNSQstC5kSk07a3vTazHJUofzEa_Pa_YXsVz9Va2Je7KktQ4yzHq37fkBoYvHcGQcr_GYr_Ozi6_zNDJNeO3eWbZV94py9QQCSdkYqm4_F8qVqGHj9-xCFsO11IbtARe3JWnoi_TWIFj5o9O1484QvVejWPkzsYluQGiRQ03M?purpose=inline)

Rahul's product

Amit's product

[Rise - White          – DeathByZero](https://images.openai.com/static-rsc-4/adsJ1IEzdO99vR7pidjn_mVgcqc9wYhd_moVzxi5DKtOwz3V5gicm2Cvc6Z3XyDLax6LI578ekdcMwjNxEGQwYrAMnIpRguhBix0bm2fMcy78l1GAOUrWwT4uwZ2gm5FoKa4xse5QJ8GAdTS88jSdN_qTUZK44cCKfAOgcqX9iA?purpose=inline)

Priya's product

**Relevant product advertisements**

Each person may receive an ad featuring relevant catalogue items.

Meta's catalogue retargeting supports showing relevant products based on previous product interactions, including products left in a basket.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://business.facebook.com\&sz=32)

Meta for Business+1



## **11.2 What do you need?**

- Meta Commerce catalogue.
- Correct product IDs.
- Product images.
- Product names.
- Prices.
- Product availability.
- Pixel/CAPI event integration.
- Matching content IDs between events and catalogue.
- Eligible Sales campaign configuration.

## **11.3 Example campaign configuration**

| Level            | Configuration                       |
| ---------------- | ----------------------------------- |
| Campaign         | `RT_CATALOG_SALES`                  |
| Objective        | Sales                               |
| Budget           | ₹500/day, illustrative              |
| Ad Set           | Website conversion                  |
| Performance goal | Maximize purchases                  |
| Audience         | Relevant website/catalogue engagers |
| Exclusion        | Purchasers, where appropriate       |
| Placements       | Advantage+ placements               |
| Ad               | Catalogue-based ad                  |
| Creative         | Dynamic product information         |
| CTA              | Shop Now                            |

This is especially useful when you have a large product catalogue and frequently changing inventory.

# **12. Important distinction: Retargeting vs Lookalike Audiences**

These two concepts are often confused.

They serve different purposes.

Retargeting

**Custom Audience**

You target people who have already interacted with your business or are present in an eligible customer data source.

Example: People who viewed your T-shirt in the last 14 days.

Acquisition

**Lookalike Audience**

You use a source Custom Audience to find new people who share characteristics with that source audience.

Example: Find new potential customers similar to your previous purchasers.

Example:

```mermaid
flowchart TD
    A["Existing Purchasers"] --> B["Customer Custom Audience"]
    B --> C["Retarget Existing Customers"]
    B --> D["Create Lookalike Audience"]
    D --> E["Find New Potential Customers"]
    E --> F["Acquisition Campaign"]
```
A Lookalike Audience is not itself a retargeting audience. It is an audience-expansion/acquisition strategy.

Meta distinguishes Custom Audiences from Lookalike Audiences in its audience tools.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://business-auth.facebook.com\&sz=32)

Facebook Business Auth+1



# **13. Important mistakes to avoid in retargeting**

These are common mistakes that can waste advertising budget.

| Mistake                                                 | Correct approach                                       |
| ------------------------------------------------------- | ------------------------------------------------------ |
| Retargeting all visitors with the same advertisement    | Segment visitors according to their actions            |
| Showing product ads to existing purchasers              | Exclude purchasers where relevant                      |
| Using very long retention windows for high-intent users | Test shorter windows for recent purchase intent        |
| Showing discounts to everyone                           | Test product benefits and reassurance before discounts |
| Creating too many tiny audiences                        | Combine related audiences when appropriate             |
| Ignoring audience overlap                               | Use inclusion and exclusion rules                      |
| Sending users to the homepage                           | Send them to the relevant product or collection        |
| Using incorrect Pixel events                            | Validate event implementation in Events Manager        |
| Incorrect catalogue product IDs                         | Match catalogue IDs and event content IDs              |
| Ignoring frequency                                      | Monitor frequency and creative fatigue                 |
| Spending too much on small audiences                    | Match budget to eligible audience size                 |
| Assuming every visitor is identifiable                  | Account for matching limitations and consent           |

## **13.1 A particularly important warning: Advantage+ audience**

Remember the Advantage+ audience settings in your previous screenshots?

They matter here.

Meta's current Advantage+ audience system can treat Custom Audiences as audience suggestions and expand delivery beyond the original audience.

That means selecting a product-viewer audience does not always guarantee that only product viewers will receive your advertisement.

For strict retargeting:

1. Check whether Advantage+ audience is enabled.
2. Check whether your Custom Audience is an audience suggestion or a targeting control.
3. Use original audience options where available if you need strict inclusion.
4. Configure customer exclusions using the available audience controls.
5. Verify the resulting audience settings before publishing.

Meta documents that Advantage+ audience can expand beyond selected audience suggestions, while certain controls and exclusions remain available.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://en-gb.facebook.com\&sz=32)

Meta for Business+1



This is particularly important when you are trying to run separate campaigns for product viewers, cart abandoners and checkout abandoners.

# **14. My recommended retargeting infrastructure for Lane&Life**

If I were setting up the entire retargeting system for this e-commerce business, I would initially create the following audiences.

**Audience infrastructure**

Implementation blueprint

**TOFU audiences**

CA_IG_Engagers_30D

CA_FB_PageEngagers_30D

CA_VIDEO_AllViewers_30D

CA_VIDEO_HighlyEngaged_30D

CA_WEB_AllVisitors_30D

**MOFU audiences**

CA_WEB_CategoryView_30D

CA_WEB_ProductView_14D

CA_LEAD_OpenNoSubmit_30D

CA_IG_Messagers_30D

**BOFU audiences**

CA_WEB_AddToCart_7D

CA_WEB_Checkout_7D

CA_WEB_Purchasers_180D

**Customer retention audiences**

CA_CRM_FirstTimeCustomers

CA_CRM_RepeatCustomers

CA_CRM_HighValueCustomers

CA_CRM_InactiveCustomers

These are suggested audience names, not all guaranteed source options. Configure each audience only when you have the required events, assets and eligible data.

## **Recommended campaign structure**

I would initially organize the campaigns like this:

| Campaign                    | Target audience                        | Objective        |
| --------------------------- | -------------------------------------- | ---------------- |
| RT_01_Social_Engagement     | Instagram, Facebook and video engagers | Traffic or Sales |
| RT_02_Product_Consideration | Product and category viewers           | Sales            |
| RT_03_Cart_Recovery         | Add-to-cart users                      | Sales            |
| RT_04_Checkout_Recovery     | Checkout initiators                    | Sales            |
| RT_05_Lead_Recovery         | Incomplete lead form users             | Leads            |
| RT_06_Customer_Retention    | Previous purchasers                    | Sales            |

You don't necessarily need six separate campaigns from day one. If your audience sizes are small, combine related segments into fewer ad sets and avoid fragmenting your budget.

# **15. Final understanding: The complete retargeting system**

```mermaid
flowchart TD
    A["Business launches marketing activities"] --> B["Collect audience signals"]

    B --> C["Website Pixel and CAPI"]
    B --> D["Facebook and Instagram"]
    B --> E["Video and Ads"]
    B --> F["Lead Forms and App"]
    B --> G["CRM and Customer Lists"]

    C --> H["Build Custom Audiences"]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I["TOFU: Social and Video Engagers"]
    H --> J["MOFU: Website and Product Viewers"]
    H --> K["BOFU: Cart and Checkout"]
    H --> L["Customers and Previous Buyers"]

    I --> M["Discovery Retargeting"]
    J --> N["Product Consideration Retargeting"]
    K --> O["Purchase Recovery"]
    L --> P["Retention and Cross-sell"]

    M --> Q["Relevant Advertisement"]
    N --> Q
    O --> Q
    P --> Q

    Q --> R["Ad Auction and Delivery"]
    R --> S["Customer Interaction"]
    S --> T["Lead or Purchase"]
    T --> U["Event Measurement"]
    U --> V["Update Audiences and Exclusions"]
    V --> H
```
## **What you should remember**

1. Retargeting starts with collecting user interactions from websites, social media, videos, forms, apps and customer databases.
2. Custom Audiences organize those interactions into groups.
3. The Ad Set level is where you configure which audiences to include and exclude.
4. Your campaign objective should match the action you want the customer to take.
5. Your Ad should address the customer's current buying stage.
6. Purchasers should generally be excluded from campaigns designed to recover non-purchasers.
7. Pixel and Conversions API help collect and measure website events, but matching is never guaranteed.
8. Frequency, audience size, budget and creative fatigue must be monitored.
9. Dynamic catalogue ads can automate product-specific retargeting.
10. Retargeting and Lookalike Audiences serve different purposes.

## **16. Practical implementation exercise**

I recommend implementing the following exercise using a test e-commerce website or an actual store with permission to advertise.

**Retargeting implementation tracker**

0/26

**Tracking setup**

Install Meta Pixel

Configure PageView and ViewContent

Configure AddToCart and InitiateCheckout

Configure Purchase with value and currency

Set up Conversions API and event deduplication where appropriate

Test events in Events Manager

**Audience creation**

Create website visitors audience

Create product viewers audience

Create AddToCart audience

Create checkout initiators audience

Create purchasers audience

Create Instagram engagement audience

Create video engagement audience

Create lead form incomplete audience

Create customer list audience

**Campaign creation**

Build social engagement retargeting campaign

Build product viewer retargeting campaign

Build abandoned cart campaign

Build checkout recovery campaign

Build customer retention campaign

**Performance analysis**

Check audience sizes and match availability

Monitor frequency and reach

Compare cost per purchase

Analyze audience overlap

Check purchase event attribution

Optimize creatives and budget

Reset progress

**My recommendation:** Before creating six retargeting campaigns, first build and validate the five most important website audiences: All Visitors, Product Viewers, AddToCart, InitiateCheckout and Purchasers. Then create the campaign exclusions around these five audiences. Once that foundation works, add social, video, lead-form and CRM audiences.

For additional reference, these official Meta resources are useful:

- [Meta – Retargeting and Custom Audiences](https://business.facebook.com/business/goals/retargeting?utm_source=chatgpt.com)
- [Meta – Website Custom Audience creation](https://z-p4-lookaside.fbsbx.com/business/help/1474662202748341?utm_source=chatgpt.com)
- [Meta Pixel and website tracking](https://eventsmanager.facebook.com/business/tools/meta-pixel?utm_source=chatgpt.com)
- [Meta – Lead form engagement audiences](https://z-p4-lookaside.fbsbx.com/business/help/900802126698360?utm_source=chatgpt.com)
- [Meta – Advantage+ Audience](https://en-gb.facebook.com/business/ads/meta-advantage-plus/audience?utm_source=chatgpt.com)

The key idea is that retargeting isn't just showing another advertisement to someone who visited your website. It is building a system that recognizes eligible customer interactions, segments people according to their latest meaningful actions, delivers relevant messages and measures whether those interactions lead to revenue.
