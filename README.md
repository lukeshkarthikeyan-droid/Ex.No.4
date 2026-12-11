# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 12/11/2026                                                                           
### REGISTER NUMBER : 212225060143
## Aim: 
To write prompts for the following prompting techniques, compare their outputs using different AI tools, and evaluate the results using any one evaluation method (e.g., a rubric):

1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain-of-Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting
## Output:
# **Generative AI Prompting Techniques for an E-Commerce Customer Support System**

### **1. Define the Scenario and Use Case**

\- **Scenario:** An online retail store aims to enhance customer experience, reduce cart abandonment, and automate customer support using Generative AI. The system will help shoppers find suitable products, resolve order-related queries, and manage returns efficiently.

\- **Target Audience:** Online shoppers, e-commerce store managers, and customer support teams.

\- **Main Objectives:**

- Increase conversion rates through personalized product recommendations.
- Reduce customer support response time by 50%.
- Automate order tracking, refund eligibility checks, and FAQ handling.
- Minimize cart abandonment through proactive customer assistance.

### **2. Prompt Generation for Different Prompt Patterns**

#### **A. Zero-shot Prompting**

**Prompt:**

"Suggest three budget-friendly wireless earbuds priced under ₹3,000 that are suitable for daily gym workouts. List one important feature of each product."

**Sample Output (AI Tool 1 – ChatGPT / AI Tool 2 – Gemini):**

1\. **OnePlus Nord Buds 3 Pro**

- Key Feature: IP55 dust and sweat resistance, along with up to 49dB Active Noise Cancellation (ANC).

2\. **Realme Buds Air 6**

- Key Feature: IP55 water resistance, 12.4mm Deep Bass Drivers, and fast charging that provides up to 7 hours of playback with 10 minutes of charging.

3\. **Realme Buds T310**

- Key Feature: IP55 sweat protection, 46dB Hybrid ANC, and up to 40 hours of total battery life.

#### **B. Few-shot Prompting**

**Prompt:**

"Classify the sentiment of each e-commerce customer review and assign an appropriate issue category based on the following examples:

\- Review: 'The dress fits perfectly and arrived a day early!'\
Sentiment: Positive | Category: Delivery & Sizing

\- Review: 'The zipper broke on the first day of use.'\
Sentiment: Negative | Category: Product Quality

\- Review: 'The shoes are comfortable, though the box was slightly damaged.'\
Sentiment: Neutral | Category: Packaging"

**Sample Output:**

Negative | Category: Product Quality & Customer Support

#### **C. Chain-of-Thought (CoT) Prompting**

**Prompt:**

"A customer purchases a jacket worth ₹4,000 using a 20% discount coupon. Later, the customer returns the jacket, and the store deducts a ₹150 return shipping fee on discounted items. Calculate the exact refund amount step by step."

**Sample Output:**

- **Step 1:** Original price of the jacket = ₹4,000.
- **Step 2:** Calculate the 20% discount = 20% of ₹4,000 = ₹800.
- **Step 3:** Amount paid by the customer = ₹4,000 − ₹800 = ₹3,200.
- **Step 4:** Deduct the return shipping fee = ₹3,200 − ₹150 = ₹3,050.

**Final Refund Amount: ₹3,050**

#### **D. Persona Pattern**

**Prompt:**

"Act as a senior E-Commerce Conversion Rate Optimization (CRO) specialist. A fashion website currently has a 72% cart abandonment rate on mobile devices. Suggest three practical and effective strategies to reduce this rate."

**Sample Output:**

1\. **Eliminate Unexpected Costs Before Checkout:** Display shipping charges, taxes, and free-shipping eligibility directly in the shopping cart to prevent customers from encountering unexpected costs during the final checkout stage.

2\. **Enable One-Tap Express Checkout and Guest Mode:** Avoid mandatory account creation and provide convenient payment options such as Apple Pay, Google Pay, and UPI. This reduces the effort required to complete purchases on mobile devices.

3\. **Provide Size Confidence and Easy Return Assurance:** Display size recommendations, such as a "True to Size" indicator, along with a clear "Free 30-Day Returns" message near the checkout button to increase customer confidence.

#### **E. Reverse Prompting**

**Prompt:**

"I want to create high-converting product descriptions for eco-friendly skincare products for my e-commerce store. Before writing the description, ask me five essential questions to gather the information required to create an effective product description."

**Sample Output:**

1\. What is the specific product, and what are its main ingredients? (For example, a hydrating hyaluronic acid serum or a bamboo charcoal cleanser.)

2\. Who is your target audience, and what primary skin concern does the product address? (For example, professionals with sensitive or dry skin.)

3\. What makes the product environmentally friendly? (For example, refillable glass packaging, zero-waste products, organic certifications, or vegan and cruelty-free ingredients.)

4\. What tone and style should the brand follow? (For example, professional and trustworthy, warm and natural, or playful and minimalist.)

5\. Where will the product description be published, and what is the preferred word count? (For example, a 150-word Shopify product description or a short Amazon product listing.)

#### **F. Graph Prompting**

**Prompt:**

"Represent the relationships between the following e-commerce entities using a structured knowledge graph in the format Node → Relationship → Node. The purpose is to develop a product recommendation engine.

Entities:

- Customer: Riya
- Product: Running Shoes
- Category: Footwear
- Brand: Nike
- Accessory: Ankle Socks
- Review: 5-Star"

**Sample Output:**

1\. (Customer: Riya) → [PURCHASED] → (Product: Running Shoes)

2\. (Product: Running Shoes) → [BELONGS_TO] → (Category: Footwear)

3\. (Product: Running Shoes) → [MANUFACTURED_BY] → (Brand: Nike)

4\. (Product: Running Shoes) → [FREQUENTLY_BOUGHT_WITH] → (Accessory: Ankle Socks)

5\. (Customer: Riya) → [WROTE] → (Review: 5-Star) → [FOR] → (Product: Running Shoes)

#### **G. Active Prompting**

**Prompt:**

"Consider the following three ambiguous customer support queries received by an e-commerce store:

1. 'It doesn't work.'
2. 'Where is my stuff?'
3. 'I want my money back.'

Identify which query creates the highest uncertainty for an automated customer support bot. Explain the reason and provide an appropriate clarifying response to resolve the customer's issue."

**Sample Output:**

**Query 1: "It doesn't work." has the highest uncertainty for an automated customer support bot.**

**Reasons for High Uncertainty:**

\- **Missing Subject ("It"):** The word "It" does not clearly identify the problem. It could refer to a defective product, a discount coupon that is not working, a payment gateway error, a broken tracking link, or an account login issue.

\- **Multiple Possible Intentions:** The query does not indicate whether the issue is related to a purchase, a website problem, or a product received by the customer. Automatically selecting the wrong support category may result in irrelevant troubleshooting steps and reduce customer satisfaction.

**Ideal Clarifying Response:**

"Sorry you're experiencing this issue! Could you please clarify what isn't working? Is it a product you purchased, a payment or checkout issue, a discount code, or something related to your account? I'll help you resolve it."

## **Conclusion**

In this experiment, seven different prompt engineering techniques—Zero-shot, Few-shot, Chain-of-Thought, Persona, Reverse, Graph, and Active Prompting—were successfully designed and implemented in an E-Commerce Customer Support and Product Recommendation System.

The results demonstrated that structured techniques, such as Few-shot and Chain-of-Thought Prompting, improve response accuracy, logical reasoning, and output formatting compared to basic Zero-shot Prompting. Additionally, advanced techniques, including Persona, Reverse, Graph, and Active Prompting, effectively address specialized e-commerce requirements such as conversion optimization, interactive information gathering, product relationship mapping, and clarification of ambiguous customer queries.

Overall, the experiment highlights that selecting the appropriate prompt engineering technique plays an important role in improving the accuracy, reliability, and effectiveness of Generative AI in automated e-commerce applications.
## Result:

The various types of prompts for the E-Commerce use case were designed and compared across different AI tools successfully.
