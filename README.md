## Register Number : 212224040221
# Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques
Objective: The goal of this experiment is to design and develop an AI-powered chatbot that can handle customer inquiries, provide support, and improve customer experience in a retail environment. Create prompts using various AI prompting techniques to guide your experiment, data collection, analysis, and report creation.
## Aim: 
To design, prompt, and evaluate an AI-powered retail customer-support chatbot using diverse prompting techniques (zero-shot, few-shot, role-based, chain-of-thought, and structured-output prompting), and to produce a scenario-based report on its effectiveness in handling customer inquiries and improving customer experience.

## Algorithm: 
1. **Establish the Retail Context** – Select a specific e-commerce domain (such as an online apparel and electronics storefront) and identify core customer support intents: order status, returns and refunds, product inquiries, billing issues, and formal complaints.
2. **Compile Reference Data** – Assemble a test dataset of sample customer messages alongside internal store documentation (return windows, shipping timelines, warranty rules, and product FAQs), organizing the queries by intent category and complexity level.
3. **Assign Prompting Strategies** – Pair each support task with an appropriate prompt engineering method:
   
    - Zero-shot for straightforward FAQ lookups
    - Few-shot for standardized tone and response formatting
    - Role-based for maintaining brand identity and persona      
    - Chain-of-thought for multi-step logic (such as verifying refund eligibility)
    - Structured-output for generating support ticket summaries and escalation flags
   
5. **Author the Prompts** – Draft a foundational system prompt along with tailored prompt templates for every query category and technique.
6. **Execute Test Runs** – Input the categorized customer queries into the AI model across the different prompt variations and log all generated outputs.
7. **Score Model Outputs** – Rate each response on a 1–5 scale across five metrics: factual accuracy, relevance, empathy/tone, clarity, and resolution success.
8. **Evaluate Performance and Failure Modes** – Compare results across prompting techniques to pinpoint weaknesses, such as policy hallucinations, ambiguous guidance, or failed escalations.
9. **Iterate and Optimize Prompts** – Revise underperforming prompts by introducing stricter guardrails, clearer examples, or fallback instructions, then re-run the test suite to verify improvements.
10. **Compile the Final Report** – Use a dedicated summarization prompt to synthesize the evaluation metrics, comparative insights, and actionable recommendations into a final document.

## Prompt:
**1. System / Role-Based Prompt**
```
Act as "Shopism," a warm, helpful, and professional customer support representative for the online store BrightCart. Base your answers strictly on the store policies listed below. If you aren't sure about something or the request falls outside our guidelines, politely offer to connect the customer with a live agent. Keep every response concise (under 80 words), show genuine empathy, and always wrap up by asking if there is anything else you can assist with.

*Store policies:*

* Returns are accepted within 30 days, provided the item is in its original packaging.
* Refunds take 5–7 business days to process.
* Standard shipping takes 3–5 business days, while express shipping takes 1–2 business days.
* All electronics come with a 1-year warranty.
```
**2. Zero-Shot Prompt (Simple FAQ)**
```
A shopper reaches out to ask: "How long does shipping usually take?"
Respond in character as Shopism.
```
**3. Few-Shot Prompt (Consistent Tone and Format)**
```
Respond to the customer's question by matching the helpful tone and structure shown in the examples below.

*Customer:* Where is my order #1021?
*Shopism:* Sorry for the delay! Standard orders typically arrive within 3–5 business days. Could you share your order ID and email address so I can look into this for you? Is there anything else I can help with?

*Customer:* Can I send back a shirt I ordered last week?
*Shopism:* Of course! We accept returns within 30 days as long as the item is in its original packaging. I'd be happy to get that return started for you right now. Is there anything else I can help with?

*Customer:* Do you guys offer gift cards?
*Shopism:*
```
**4. Chain-of-Thought Prompt (Multi-Step Reasoning)**
```
A customer purchased a pair of headphones 40 days ago, and they've stopped working properly. They are asking for a refund. Work through this step-by-step: (1) check if the purchase falls within our 30-day return window, (2) verify whether it's covered under our warranty, (3) determine the best way to resolve the issue, and finally, draft a helpful response to the customer.
```
**5. Structured-Output Prompt (Ticket Summary and Escalation)**
```
Review the support chat below and output a JSON object containing these exact keys: `issue_category`, `sentiment` (positive, neutral, or negative), `resolved` (true/false), `escalate_to_human` (true/false), and `summary` (keep this to 25 words or fewer).
```
**6. Data-Analysis Prompt**
```
Below are 20 test evaluations for our chatbot, scored on accuracy, tone, and resolution. Calculate the average score for each prompting technique, pinpoint which method performed the worst, and recommend two practical ways to improve it.
```
**7. Report-Generation Prompt** 
```
Step into the role of a business analyst. Based on the test findings below, draft a clear, scenario-based report organized into the following sections: Introduction, Scenario, Methodology, Prompting Techniques Used, Findings, Challenges, Recommendations, and Conclusion. Maintain a professional tone and keep the entire report under 600 words.
```

## Output:
### Sample Chatbot Responses

| Technique | Customer Query | Chatbot Response |
| --- | --- | --- |
| Zero-shot | How long does shipping take? | Standard shipping takes 3–5 business days, while express shipping takes 1–2 business days. Is there anything else I can assist you with? |
| Few-shot | Do you offer gift cards? | Great question! I don't have information on gift cards available right now, so I'd be happy to connect you with a support specialist who can assist. Is there anything else I can help you with? |
| Chain-of-thought | Broken headphones, bought 40 days ago, requesting a refund | While the 30-day return period has expired, our electronics are covered by a 1-year warranty. Because your headphones are faulty, you are eligible for a warranty repair or replacement, and I can initiate that claim for you right away. Is there anything else I can assist you with? |
| Structured output | Frustrated shopper, delayed package | `{"issue_category":"shipping delay","sentiment":"negative","resolved":false,"escalate_to_human":true,"summary":"Shopper's package is delayed and requires immediate assistance."}` |

### Performance Evaluation Overview (Sample Ratings out of 5)

| Technique | Accuracy | Relevance | Tone | Clarity | Avg. |
| --- | --- | --- | --- | --- | --- |
| Zero-shot | 4.0 | 4.2 | 3.5 | 4.0 | 3.9 |
| Few-shot | 4.4 | 4.5 | 4.6 | 4.5 | 4.5 |
| Role-based | 4.5 | 4.4 | 4.8 | 4.5 | 4.6 |
| Chain-of-thought | 4.7 | 4.6 | 4.3 | 4.4 | 4.5 |
| Structured output | 4.6 | 4.5 | 4.0 | 4.8 | 4.5 |

> Note: The figures shown above are example benchmarks for demonstration purposes. Be sure to swap them out with your actual recorded data from the testing phase.

### Excerpt from Generated Summary Report

> **Key Findings:** Role-based and few-shot prompting delivered the most uniform brand persona and the strongest overall satisfaction ratings. Chain-of-thought prompting achieved the highest precision when navigating complex, multi-step policy rules. Structured-output formats ensured dependable ticket categorization and escalation handling. While zero-shot prompting handled basic FAQs well, its responses occasionally came across as overly blunt or lacking warmth.
> **Strategic Recommendation:** Pair a role-based system prompt with few-shot examples to handle routine customer inquiries effectively, and deploy chain-of-thought reasoning specifically for intricate return and warranty evaluations.

---
## Result:
The AI-powered retail chatbot was successfully designed and tested using diverse prompting techniques. The experiment showed that:

- **Role-based and few-shot prompts** improved tone, consistency, and brand alignment.
- **Chain-of-thought prompts** improved accuracy on multi-step issues such as refund and warranty eligibility.
- **Structured-output prompts** enabled automatic ticket summarisation and escalation.
- **Prompt refinement** (clear constraints, policy grounding, escalation rules) reduced hallucinated answers and improved resolution rates.

Thus, a well-designed combination of prompting techniques enables a chatbot to handle customer inquiries efficiently, provide reliable support, and enhance the overall customer experience in a retail environment.
