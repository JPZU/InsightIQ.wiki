# Marketing and Sales Strategy

## 7. Finances

### Pre-Operational Budget

This budget outlines the resources required to develop the **InsightIQ MVP**, from planning through the completion of Sprint 3.

| **CATEGORY**                                   | **SOURCE**                              | **TOTAL (COP)** |
|------------------------------------------------|------------------------------------------|------------------|
| PERSONNEL (Developers, UX, AI)                 | Own (team contribution)                  | $0               |
| EQUIPMENT (Laptops, accessories)               | Own                                       | $7,000,000       |
| SOFTWARE (Licenses, APIs, tools)               | OpenAI API credits, Own                  | $100,000         |
| MATERIALS (Notebooks, stationery, etc.)        | Own                                       | $200,000         |
| FIELD VISITS (Interviews, validation)          | Own                                       | $0        |
| BIBLIOGRAPHIC MATERIAL                          | Own (academic repositories)              | $0               |
| PUBLICATIONS, PATENTS, SOFTWARE REGISTRATION   | Not applicable at this stage             | $0               |
| TECHNICAL SERVICES                              | Not applicable                            | $0               |
| TRAVEL (Meetings outside campus)               | Own                                       | $0         |
| **TOTAL**                                       |                                           | **$7,300,000**   |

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
| **TOTAL FIXED COSTS**                       | **$570,000**            |

---

### Variable Cost Plans per Client

To account for different usage levels, we define **two pricing tiers** based on the number of monthly queries each client can make:

| **Plan**       | **Monthly Queries** | **Estimated Cost per Client (COP)** |
|----------------|---------------------|-------------------------------------|
| Basic Plan     | 50                  | $18,000                             |
| Premium Plan   | 100                 | $30,000                             |

#### How the estimates were calculated

Each query to the LLM (e.g., GPT-3.5-turbo) consumes tokens depending on the size of the prompt and the response. On average, we assume:

- **1 query ≈ 1,000 tokens**
- **OpenAI pricing: $0.0015 USD per 1,000 tokens**

##### **Basic Plan (50 queries/month)**

- 50 queries × 1,000 tokens = **50,000 tokens**
- 50,000 tokens × $0.0015 USD = **$0.075 USD**
- $0.075 USD × ~4,000 COP/USD ≈ **300 COP**

To ensure system sustainability, we **multiply this base by a factor of 60x** to account for:
- Longer or more complex responses (e.g., with tables or charts)
- Retry attempts due to failed requests
- Infrastructure, file storage, backups
- Overhead (monitoring, alerting, platform logs)

- **Final estimated cost: ~18,000 COP per client/month**

##### **Premium Plan (100 queries/month)**

- 100 queries × 1,000 tokens = **100,000 tokens**
- 100,000 tokens × $0.0015 USD = **$0.15 USD**
- $0.15 USD × ~4,000 COP/USD ≈ **600 COP**

Applying the same 50x margin for usage and operations:

- **Final estimated cost: ~30,000 COP per client/month**

---

These estimations ensure the platform remains profitable even under high usage while remaining affordable for SMEs.


## First year of operation

### Type of product or service to be offered and sales value per unit or customer

### Projection in the first year of operation

## Balance and break-even point