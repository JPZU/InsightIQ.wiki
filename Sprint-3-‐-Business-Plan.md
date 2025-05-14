Here we present the updated and final version of the Business Plan.

# Marketing and Sales Strategy

InsightIQ is designed for small and medium-sized enterprises (SMEs) that lack dedicated data science teams but still need to make data-driven decisions. Our tool empowers business owners and managers to interact with their data through natural language—without needing to learn SQL or rely on technical support.

**Key Value Propositions:**
- **Accessibility**: No need for specialized knowledge—users can ask questions in plain language.
- **Speed & Efficiency**: Rapid access to inventory information, performance reports, and alerts.
- **Customization & Insights**: Graphical visualizations like pie charts, automatic synthetic data generation for testing, and intelligent business recommendations.

## Marketing Strategy

To reach our audience effectively, we will implement a multi-channel marketing strategy focused on digital presence and community engagement:

- **Social Media Marketing (Estimated Monthly Cost: COP 640,000)**
We will run targeted ad campaigns on platforms like LinkedIn, Facebook, and Instagram to reach SME owners and managers, showcasing demo videos and customer testimonials.

- **Content Marketing & SEO (Estimated Monthly Cost: COP 450,000)**
Regular blog posts and case studies will be published on our website, answering common business data questions and showcasing how InsightIQ solves them. These articles will be optimized for search engines to improve organic reach.

- **Email Campaigns (Free with development tools)**
We'll create segmented mailing lists based on industry and business size, sending newsletters with insights, product updates, and promotional offers.

- **Free Trials and Referral Program (Cost absorbed under operational expenses)**
Offering a 14-day free trial and encouraging users to invite other businesses via a referral incentive program (e.g., 1 free month per referral).

## Sales Strategy
Our pricing is structured to be transparent and scalable, appealing to businesses with different data needs:

- Basic Plan: Up to 500 queries/month — COP 180.000

- Premium Plan: Up to 1000 queries/month — COP 300.000

Clients can upgrade at any time.

We will also offer personalized attention for new clients, walking them through uploading their database, asking their first queries, and using data visualization features.

## Finances

### Pre-Operational Budget

This budget outlines the resources required to develop the **InsightIQ MVP**, from planning through the completion of Sprint 3.

| **CATEGORY**                                   | **SOURCE**                              | **TOTAL (COP)** |
|------------------------------------------------|------------------------------------------|------------------|
| PERSONNEL (Developers, UX, AI)                 | Own (team contribution)                  | $7,117,500          |
| EQUIPMENT (Laptops, accessories)               | Own                                       | $7,000,000       |
| SOFTWARE (Licenses, APIs, tools)               | OpenAI API credits, Own                  | $100,000         |
| MATERIALS (Notebooks, stationery, etc.)        | Own                                       | $200,000         |
| FIELD VISITS (Interviews, validation)          | Own                                       | $0        |
| BIBLIOGRAPHIC MATERIAL                          | Own (academic repositories)              | $0               |
| PUBLICATIONS, PATENTS, SOFTWARE REGISTRATION   | Not applicable at this stage             | $0               |
| TECHNICAL SERVICES                              | Not applicable                            | $0               |
| TRAVEL (Meetings outside campus)               | Own                                       | $0         |
| **TOTAL**                                       |                                           | **$14,417,500**   |

---

### Operational Budget

Once the product is launched, ongoing infrastructure and services must be maintained. Below are the expected monthly fixed and variable costs:

#### **Fixed Costs (monthly)**

| **Category**                                 | **Monthly Cost (COP)** |
|---------------------------------------------|-------------------------|
| AWS Hosting (EC2 + RDS)                     | $250,000                |
| Domain and SSL Certificates                 | $30,000                 |
| Development Tool Licenses                   | $50,000                 |
| Technical Maintenance (basic support)       | $200,000                |
| Subdomains and automated backups            | $40,000                 |
| Advertising                    | $1,090,000               |
| Content Creation (SEO, blog)                | $100,000                |
| Graphic Design & Visual Assets              | $30,000                 |
| **TOTAL FIXED COSTS**                       | **$1,790,000**            |

---

### Variable Cost Plans per Client

To account for different usage levels, we define **two pricing tiers** based on the number of monthly queries each client can make:

| **Plan**       | **Monthly Queries** | **Estimated Cost per Client (COP)** |
|----------------|---------------------|-------------------------------------|
| Basic Plan     | 500                  | $180.000                             |
| Premium Plan   | 1000                 | $300.000                             |

#### How the estimates were calculated

Each query to the LLM (e.g., GPT-3.5-turbo) consumes tokens depending on the size of the prompt and the response. On average, we assume:

- **1 query (*include input and output*) ≈ 1,000 tokens**
- **OpenAI pricing: $0.0030 USD per 1,000 tokens**

##### **Basic Plan (500 queries/month)**

- 500 queries × 1,000 tokens = **500,000 tokens**
- 500,000 tokens × $0.0000030 USD = **$1.5 USD**
- $1.5 USD × ~4,000 COP/USD ≈ **6.000 COP**

To ensure system sustainability, we **multiply this base by a factor of 10x** to account for:
- Longer or more complex responses (e.g., with tables or charts)
- Retry attempts due to failed requests
- Infrastructure, file storage, backups
- Overhead (monitoring, alerting, platform logs)

- **Final estimated cost: ~180.000 COP per client/month**

##### **Premium Plan (1.000 queries/month)**

- 1000 queries × 1,000 tokens = **1.000.000 tokens**
- 1.000.000 tokens × $0,0000030 USD = **$3 USD**
- $3 USD × ~4,000 COP/USD ≈ **12.000 COP**

Applying the same 8x margin for usage and operations:

- **Final estimated cost: ~300.000 COP per client/month**

---

These estimations ensure the platform remains profitable even under high usage while remaining affordable for SMEs.


## First year of operation

This section presents a monthly projection for InsightIQ's first year of operations, estimating the number of clients the platform will serve and the associated revenues, costs, and net income. The projection spans 12 months, accounting for both market dynamics and the expected adoption curve of artificial intelligence (AI) technologies among small and medium enterprises (SMEs) in Colombia.

### Market Basis and Assumptions

According to the report “Una mirada a las mipymes en Colombia” (Feb. 2024), Colombia has approximately 1.735 million companies, of which:
* 92% are microenterprises (excluded due to limited digital transformation readiness),
* 0.5% are large enterprises (excluded due to demand for more complex solutions),
* The remaining 130,000 companies are classified as small and medium enterprises (SMEs) — our target segment.

A study by Microsoft (March 2025) titled "AI in Micro, Small, and Medium Enterprises: Trends, Challenges and Opportunities” reveals that:

> - **66%** of SMEs in Colombia already use AI-based tools.
> - **67%** have invested or plan to invest in AI solutions in the near future.

Based on these figures and market readiness, we conservatively estimate that **0.1% of the total SME market** (130 enterprises) will actively explore lightweight AI tools for structured data analytics in the coming year. 

Of these, assuming two-thirds will choose InsightIQ (driven by our affordable pricing, SME focus, and intuitive user experience), our projected client base for the first operational year is:

> **22 clients** (130 × 1/6 ≈ 21,6 rounded up)

The following monthly projection distributes these 22 expected clients **gradually**, reflecting realistic market penetration, marketing efforts, referrals, and word-of-mouth growth.

### Type of product or service to be offered and sales value per unit or customer

InsightIQ operates under a **SaaS (Software as a Service)** model, offering **two monthly subscription plans** designed for SMEs with varying usage levels. These plans are affordable, scalable, and require no technical expertise from users.

| **Product / Service**                         | **Unit Price per Client (COP)** |
|-----------------------------------------------|----------------------------------|
| Basic Monthly Subscription (50 queries/month) | $180.000                          |
| Premium Monthly Subscription (100 queries/month) | $300.000                        |

For the purpose of the **first-year financial projection**, we assume that **100% of clients will adopt the Basic Plan**. This conservative assumption allows us to model stable monthly income, while accounting for predictable variable costs (based on query volume and infrastructure usage).

### Projection in the first year of operation

| **Month**             | 1        | 2        | 3        | 4        | 5         | 6         | 7         | 8         | 9         | 10        | 11        | 12        |
|-----------------------|----------|----------|----------|----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| **Estimated Clients** | 1        | 2        | 3        | 5        | 7         | 9         | 12        | 14        | 16        | 18        | 20        | 22        |
| **Revenue (COP)**     | 180,000  | 360,000  | 540,000  | 900,000  | 1,260,000 | 1,620,000 | 2,160,000 | 2,520,000 | 2,880,000 | 3,240,000 | 3,600,000 | 3,960,000 |
| **Expenses (COP)**    | 1,790,000| 1,790,000| 1,790,000| 1,790,000| 1,790,000 | 1,790,000 | 1,790,000 | 1,790,000 | 1,790,000 | 1,790,000 | 1,790,000 | 1,790,000 |
| **Net Income (COP)**  | -1,610,000| -1,430,000| -1,250,000| -890,000| -530,000 | -170,000 | 370,000   | 730,000   | 1,090,000 | 1,450,000 | 1,810,000 | 2,170,000 |

## Balance and Break-even Analysis

The break-even point marks the moment when monthly revenue equals or exceeds fixed monthly expenses, resulting in a positive net income. In the case of **InsightIQ**, monthly fixed expenses amount to **1,790,000 COP**, covering cloud infrastructure (AWS), support services, software licenses, domain and SSL maintenance, and other operational costs.

Based on the updated projection for InsightIQ’s first year of operation — which reflects a gradual and realistic market adoption among small and medium enterprises (SMEs) in Colombia — the platform begins with 1 client and steadily grows to 22 clients by the end of the year. Each client is assumed to subscribe to the **Basic Plan** at **180,000 COP/month**, allowing a clear, conservative estimate of recurring revenue.

Despite this progressive growth, InsightIQ does **not reach break-even in the early months**, as monthly revenue remains below fixed expenses until **month 7**. From **month 7 onwards**, as the customer base reaches 12 and continues to expand, the platform begins generating **positive net income**, indicating an inflection point in operational sustainability.

This pattern is expected for early-stage SaaS ventures, particularly those focused on market penetration and building trust in emerging technologies like AI for business analytics. Initial losses are a normal part of the scaling process, as the company invests in acquiring customers, refining its platform, and building brand awareness. Given the growing AI adoption among Colombian SMEs — with over 66% already using or planning to use AI tools — InsightIQ is well-positioned to continue expanding and achieve **consistent monthly profitability** moving forward.

### Visual Representation: Revenue, Net Income vs. Expenses Over Time

![output (3)](https://github.com/user-attachments/assets/4cad1be9-3b1d-43d1-84e0-de9eaa3ff8fc)

# Implementation

## Timeline
The project timeline will outline the necessary stages of development and implementation for InsightIQ, accounting for realistic milestones that align with business needs rather than academic deadlines. Here's a breakdown of the project's phases:

| Phase | Duration | Description |
|----------|----------|----------|
| Phase 1: Initial Planning & Market Research | 2 Months | Conduct market research, identify target audience, and finalize the product roadmap. |
| Phase 2: MVP Development | 4 Months | Develop the MVP (Minimum Viable Product) with essential features such as natural language processing and basic data visualization. |
| Phase 3: Beta Testing & Refinement | 2 Months | Begin testing with a select group of SMEs to identify issues, gather feedback, and make necessary adjustments. |
| Phase 4: Launch | 1 Month | Officially launch the product to a broader market. |
| Phase 5: Post-Launch Support & Scaling | indefinite | Provide customer support, analyze user feedback, and scale operations based on demand. |
 
## Key Milestones
1. MVP Completion:
Successfully building the MVP with essential functionalities, including natural language queries, data storage, and basic charting. This will mark the first stage of the product that can be tested by a small group of users.
2. Beta Launch:
Launch the product to a controlled group of SMEs for beta testing. This stage is essential for refining the product based on real-world feedback, ensuring that all core features work as intended.
3. Full Product Launch:
The official release to a broader customer base. This will include an initial marketing push through ads, content marketing, and referral programs to drive adoption.
4. Break-even Point: The point where the company begins to cover its monthly expenses. Although not immediately profitable, reaching the break-even point indicates that the platform is starting to generate sustainable income.
5. Profitability: At the second year, the project should begin turning a profit, ensuring financial viability and demonstrating that the product is meeting market needs.

## Required Resources
To ensure the successful implementation of InsightIQ, the following resources will be essential:
1. Human Resources
* Development Team: Skilled developers proficient in web technologies, AI, and database management.
* UX/UI Designers: To create an intuitive and user-friendly platform that SMEs can easily interact with.
* Marketing Team: Professionals skilled in social media marketing, content creation, and SEO to effectively market the product.
2. Technological Resources
* Development Tools: Access to tools and software for coding (e.g., IDEs), APIs (such as OpenAI), and cloud infrastructure (e.g., AWS).
* Database and Hosting: Servers and database management tools for storing and processing client data. AWS will be used for hosting and maintaining the platform’s operations.
* Security Infrastructure: SSL certificates, secure payment systems, and data protection tools to ensure the safety of client data and secure transactions.
3. Financial Resources
* Capital for Development: Funding for the initial MVP development and for covering expenses like hosting, licenses, and employee salaries during the early stages.
* Marketing Budget: Dedicated funds for running ad campaigns, creating content, and running promotional offers (e.g., referral programs).
4. External Partnerships
* AI and Data Analytics Providers: Collaborating with AI providers like OpenAI for implementing language models and other machine learning tools that enhance the product’s capability.
* Advisory Board or Mentors: Access to experienced professionals in the startup space to guide strategic decisions, product development, and marketing efforts.
 
# Risks and Contingencies

**Risk Analysis**
One of the primary risks InsightIQ faces is financial sustainability during its first year of operations. According to the projections, the business will not reach the break-even point in its first year, which could stop the team’s ability to continue funding fixed costs such as cloud infrastructure, advertising, and technical support. Also, market adoption becomes another significant risk. While estimates are based on a growing trend of AI adoption among SMEs in Colombia, there's no guarantee that the predicted number of clients will convert within the first 12 months. Other risks include dependency on third-party APIs like OpenAI, which could change pricing, access terms, or service availability, impacting product functionality and profits for the business. Additionally, low engagement with the free trial or referral program may interfere with growth and delay customer acquisition.

**Contingency Strategies**
To mitigate these risks, InsightIQ will implement several contingency strategies. First, the team will maintain an emergency fund using team-contributed resources to cover potential funding gaps during the first year. Simultaneously, a more efficient operational model will be enforced, prioritizing only essential costs while exploring other cheaper alternatives for services (e.g., transitioning to open-source LLMs if API prices increase). To boost the amount of customers, the free trial period will be actively monitored and optimized based on user behavior, ensuring onboarding materials and guidance are highly effective. If this doesn't work, InsightIQ will focus marketing resources towards other media channels for better visibility. Lastly, diversifying pricing plans and adding professional onboarding services could attract higher-value clients, accelerating revenue growth and bringing the business closer to more profit.

 
# Conclusions

Based on the current analysis, the project could be viable with some modifications. While the break-even point may not be reached in the first year, the financial projections are realistic and reflect a cautious growth scenario. The estimated costs, including the ones for hosting, development, and marketing, are reasonable for a digital product targeting small and medium-sized businesses in Colombia. Additionally, although there are some risks such as slow adoption of AI technologies or changes in pricing, these are manageable with careful planning and resource management.

To improve the project’s chances of success, the team has identified strategies to control expenses and maintain flexibility during the early stages. These include using affordable tools, focusing marketing efforts where they will be the most effective, and relying on an emergency fund to cover essential costs if revenue is delayed. Overall, while the project may face initial challenges, its structure, goals, and strategies suggest that it is viable and achievable with the proper adjustments and continued evaluation.


## References
1. González Patiño, J. S., & Llanes Valenzuela, M. C. (2024, February). A look at SMEs in Colombia (Una mirada a las mipymes en Colombia). Retrieved April 26, 2025, from https://www.bbvaresearch.com/wp-content/uploads/2024/02/202401_MiPymes_Colombia-1.pdf
2. Microsoft Latin America News Center. (2025, March 31). Two out of three SMEs in Colombia already use artificial intelligence to improve productivity, ensure continuity, and enhance service, study reveals. Retrieved April 26, 2025, from https://news.microsoft.com/es-xl/2-de-cada-3-mipymes-en-colombia-ya-usan-inteligencia-artificial-para-ganar-productividad-asegurar-continuidad-y-mejorar-el-servicio-revela-estudio-de-microsoft/
3. CAFAM. (2025). Salario mínimo 2025. Retrieved April 26, 2025, from https://www.cafam.com.co/noticias/salario-minimo-2025
4. OpenAI. (n.d.). API pricing. Retrieved April 26, 2025, from https://openai.com/api/pricing/
5. Canva. (n.d.). Pricing. Retrieved April 26, 2025, from https://www.canva.com/en/pricing/
6. WebFX. (n.d.). How much does it cost to advertise on Google AdWords?. Retrieved April 26, 2025, from https://www.webfx.com/blog/ppc/much-cost-advertise-google-adwords/
7. AMST. (n.d.). What’s the cost of Instagram ads?. Retrieved April 26, 2025, from https://www.amst.com/resources/whats-the-cost-of-instagram-ads-48288
