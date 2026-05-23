# Category 2: Market Gap Discovery Prompts

## Prompt 1: Comprehensive Market Gap Analysis

**When to use:** Finding underserved segments, identifying white space opportunities

```
Analyze the [Industry] market to identify gaps — areas where customers have unmet needs that no one serves well.

For each potential gap, provide:

1. THE UNMET NEED: Be specific about what customers can't do that they want to do
2. CUSTOMER EVIDENCE: From reviews, forums, support tickets, surveys
3. MARKET SIZE: Estimated number of customers affected and potential revenue
4. WHY NO ONE SOLVES IT: Technical barriers, economics, strategic focus, regulation
5. HOW TO SOLVE IT: What would a solution look like? What's the minimum viable approach?
6. COMPETITIVE THREAT: How quickly could a major player fill this gap?

Prioritize by opportunity score = (market_size × difficulty_to_serve) / competitive_response_time

List the top 10 gaps with specific examples and recommended actions for each.
```

**Example Output:**
#1 Gap Identified: AI Meeting Assistant for Async Teams (Score: 92)
- Gap: Remote/hybrid teams lack smart meeting summarization that works with async communication
- Evidence: 847 mentions in productivity forums, 230 G2 reviews citing this need
- Why unsolved: Requires deep calendar + video integration. Most tools do real-time, not async
- Opportunity: $2.4B market, 3M potential customers. Competitors (Otter, Fireflies) only capture 18% of async market

---

## Prompt 2: White Space Mapping

**When to use:** Market entry decisions, product strategy, investment allocation

```
Create a white space map for the [Industry] market.

Map the market across two dimensions:
- Dimension 1: [e.g., Price Range — Budget to Premium]
- Dimension 2: [e.g., Feature Sophistication — Basic to Advanced]

For each market segment, identify:
1. CURRENT PLAYERS: Who occupies this space?
2. CUSTOMER SATISFACTION: Are customers well-served?
3. PROFITABILITY: Is money being made here?
4. GROWTH TREND: Growing or declining?

Then identify white spaces where:
- No dominant player exists
- Customer satisfaction is low
- Profit pools are healthy
- Growth is positive

For each white space opportunity:
- Describe the ideal customer profile
- Estimate the market size
- Identify the key success factors
- Assess competitive risks
- Provide a go/no-go recommendation
```

---

## Prompt 3: Underserved Customer Segment Discovery

**When to use:** Segmentation strategy, targeting decisions, product-market fit

```
Identify underserved customer segments in the [Market] that competitors have overlooked.

Look for segments defined by:
- DEMOGRAPHICS: Age, income, location, industry, company size
- BEHAVIOR: Usage patterns, buying behavior, engagement style
- NEEDS: Specific jobs-to-be-done, pain points, priorities
- VALUES: Brand preferences, sustainability concerns, social factors

For each potential segment, analyze:
1. SIZE: How many potential customers exist?
2. ACCESSIBILITY: Can you reach them? What's the acquisition cost?
3. SATISFACTION: How well are they served by existing solutions?
4. WILLINGNESS TO PAY: Will they pay for a better solution?
5. STRATEGIC FIT: Does serving this segment support your broader strategy?

Provide a ranked list of the most promising underserved segments with:
- Segment profiles with specific characteristics
- Size estimates with methodology
- Acquisition strategy recommendations
- Product/market fit assessment
- Risk factors and mitigation strategies
```

---

## Prompt 4: Competitor Blind Spot Analysis

**When to use:** Finding competitive advantages, innovation opportunities

```
Identify the blind spots that major competitors have in the [Industry].

Look for areas where competitors:
1. ASSUME: What assumptions do they make that might be wrong?
2. IGNORE: What customer needs do they dismiss or deprioritize?
3. OVERSERVE: Where are they giving customers more than they need?
4. UNDERSERVE: Where are they giving customers less than they want?
5. MISPRIORITIZE: Where are they optimizing for the wrong outcomes?

For each blind spot:
- Evidence: Why is this a blind spot? What signals show it?
- Impact: How does this affect their customers?
- Opportunity: How could you exploit this blind spot?
- Risk: Why haven't others exploited it yet?

Prioritize by: opportunity size × feasibility × time to market
```

---

## Prompt Variations

### For SaaS Markets:
Focus on: workflow integration gaps, automation opportunities, data portability needs

### For Consumer Markets:
Focus on: lifestyle fit, usage occasion gaps, emotional needs, accessibility

### For Enterprise Markets:
Focus on: compliance requirements, security needs, integration complexity, support expectations

### For Platform Markets:
Focus on: developer experience gaps, ecosystem opportunities, network effects

---

## Market Gap Discovery Framework

### Step 1: Map Current Offerings
- List all major competitors and their core offerings
- Identify the "center of gravity" where most competition exists
- Find the edges where competition is thin

### Step 2: Analyze Customer Friction
- What do customers complain about most?
- Where do they need workarounds?
- What do they wish they had?

### Step 3: Assess Solution Gaps
- Why hasn't anyone solved these problems?
- What would it take to solve them?
- Who is best positioned to solve them?

### Step 4: Prioritize Opportunities
- Score each gap on: size, feasibility, timing, competitive risk
- Select the top opportunities for deeper analysis

---

## Customization Tips

1. **Specify your perspective:** "From the perspective of a new entrant, what gaps exist?"

2. **Add geographic scope:** "Focus on the North American market, with global context."

3. **Define time horizon:** "Focus on gaps that could be exploited in the next 12-24 months."

4. **Request specific evidence:** "For each gap, provide at least 3 specific examples from customer reviews."

5. **Ask for strategic options:** "For each gap, give me 3 different ways to approach capturing it."