# Founder Group Ranker: Task Definitions

This document defines the five tasks that the Founder Group Ranker function must perform to evaluate founding teams across the dimensions outlined in ESSAY.md. Each task is a `vector.completion` that compares all founder groups simultaneously and produces a probability distribution.

---

## Task 1: Technical Capability and Builder Identity Assessment

**Purpose**: Evaluate which founding team has the strongest technical capability and builder identity—the ability to actually build and ship product.

**What This Task Must Evaluate**:

The task presents all founder groups and asks the evaluator to identify which team has the strongest technical capability and builder identity by examining:

1. **Presence and Quality of Technical Founders**
   - Does the team have founders marked as `technical_founder: true`?
   - How many technical founders? (One is baseline; multiple can be powerful or redundant)
   - What is the seniority and depth of technical experience evident from work history?

2. **Evidence from `built_things` Responses**
   - **Specificity**: "Built a recommendation engine processing 10M events/day" vs. "Made some apps"
   - **Completion**: Shipped products vs. abandoned side projects
   - **Complexity**: Toy projects vs. production systems with real users
   - **Diversity**: Single-skill builder vs. full-stack capability
   - **Independence**: Built things on their own initiative vs. only as employees

3. **Builder Identity Signals**
   - Evidence of building from an early age or outside professional requirements
   - Side projects that reveal genuine curiosity and passion
   - Pattern of creating rather than just maintaining

4. **Technical Founder Equity and Role**
   - Is the technical founder a true co-founder with meaningful equity?
   - Or a hired gun with minimal stake? (concerning for technical ventures)

**Key Differentiators**:
- Strong: Multiple shipped products, specific and verifiable claims, evidence of solving hard problems, builder identity evident in narrative
- Weak: Vague "built things" descriptions, no independent projects, technical founder with minimal equity, maintenance-focused work history

**Response Structure**: Present all founder groups, ask evaluator to select the ONE team with the strongest technical capability and builder identity.

---

## Task 2: Evidence of Exceptional Capability Assessment

**Purpose**: Evaluate which founding team demonstrates the strongest evidence of exceptional capability—accomplishments that reveal they operate at a different level.

**What This Task Must Evaluate**:

The task presents all founder groups and asks the evaluator to identify which team shows the strongest evidence of exceptional past performance by examining:

1. **Quality of `impressive_thing` Responses**
   - **Ambition Level**: Did they attempt something hard or comfortable?
   - **Achievement vs. Credential**: Creating something from nothing vs. being selected/admitted
   - **Role Clarity**: Were they the driver ("I built...") or participant ("I was part of...")?
   - **Outcome Specificity**: Concrete metrics and impact vs. vague claims
   - **Difficulty**: How hard was what they accomplished? Would most people fail?
   - **Self-Awareness**: What they choose to highlight reveals values and judgment

2. **Quality of `accolades` Responses**
   - **Selectivity**: Highly competitive awards vs. participation certificates
   - **Domain Relevance**: Recognition in entrepreneurship/technology/their field
   - **Recency**: Recent achievements vs. distant past glories
   - **Source Credibility**: Recognition from respected institutions vs. unknown entities
   - **Specificity**: Named awards with context vs. vague "various honors"

3. **Work History and Education as Supporting Evidence**
   - Trajectory signals: Early promotions, unusual opportunities, increasing responsibility
   - Prestigious institutions are weak signals; what they did there matters more
   - Evidence of being selected for competitive programs or roles

4. **Team-Level Exceptionality**
   - Does the team have multiple exceptional individuals?
   - Do their exceptional qualities complement each other?
   - Is there evidence of collective achievement (previous ventures together)?

**Key Differentiators**:
- Strong: Accomplishments that make evaluators pause, concrete metrics, driver role, highly selective recognition, evidence of repeated exceptionality
- Weak: Impressive things that are actually ordinary (getting a degree, holding a job), vague claims, participant roles, credential-focused without achievement

**Response Structure**: Present all founder groups, ask evaluator to select the ONE team with the strongest evidence of exceptional capability.

---

## Task 3: Resourcefulness and Unconventional Thinking Assessment

**Purpose**: Evaluate which founding team demonstrates the greatest resourcefulness and unconventional thinking—the ability to find creative ways around obstacles.

**What This Task Must Evaluate**:

The task presents all founder groups and asks the evaluator to identify which team shows the strongest evidence of resourcefulness by examining:

1. **Quality of `hacked_system` Responses**
   - **Genuine Cleverness**: Did they find a real loophole, arbitrage, or unconventional path?
   - **Scale of Impact**: Minor optimization vs. game-changing insight
   - **Difficulty of Discovery**: Obvious hack anyone could find vs. insight requiring unusual thinking
   - **Ethical Boundaries**: Cleverness within ethical bounds vs. crossing lines
   - **Repeatability**: One lucky break vs. pattern of unconventional problem-solving

2. **Types of Positive Signals**
   - Negotiating deals that seemed impossible
   - Finding growth channels competitors overlooked
   - Getting access to resources without conventional credentials
   - Creating leverage from unexpected sources
   - Identifying arbitrage opportunities (information, attention, talent, pricing)
   - Bending rules without breaking them

3. **Types of Negative Signals**
   - Cannot think of any examples (suggests conventional thinking)
   - Examples that are actually just "working hard" (not unconventional)
   - Examples involving unethical behavior (poor judgment)
   - Examples that reveal luck rather than insight
   - Boastful tone without substance

4. **Supporting Evidence from Other Fields**
   - Work history showing unconventional career moves that paid off
   - Evidence from `built_things` of creative technical solutions
   - Evidence from `impressive_thing` of accomplishing things "the hard way"

**Key Differentiators**:
- Strong: Multiple examples of genuine cleverness, evidence of systems thinking, pattern of getting outsized results from limited resources, creativity applied to real problems
- Weak: Empty or vague responses, conventional thinking evident, examples that are actually just hard work, lucky breaks presented as cleverness

**Response Structure**: Present all founder groups, ask evaluator to select the ONE team with the strongest resourcefulness and unconventional thinking.

---

## Task 4: Team Composition and Dynamics Assessment

**Purpose**: Evaluate which founding team has the healthiest composition and dynamics—structural foundations that enable long-term success.

**What This Task Must Evaluate**:

The task presents all founder groups and asks the evaluator to identify which team has the best composition and dynamics by examining:

1. **Skill Complementarity**
   - Do founders cover essential bases (building, selling, domain expertise)?
   - Is there overlap creating redundancy or gaps creating vulnerability?
   - Are technical and non-technical skills balanced for the venture type?
   - Do roles make sense given backgrounds and experience?

2. **Equity Distribution Analysis** (from `percent_equity`)
   - **Healthy Patterns**:
     - Roughly equal splits (within 10-20% variance): mutual respect, equal contribution expected
     - Clearly differentiated splits with rationale: one founder bringing more to table
   - **Concerning Patterns**:
     - Technical founder with significantly less equity than non-technical founders
     - Very small stakes for any co-founder (<10%)
     - Equity that doesn't match apparent contribution
     - Signs of contentious negotiation or poor judgment

3. **Commitment Alignment** (from `commit_exclusively` and `in_school`)
   - Are ALL founders committed exclusively?
   - Mixed commitment levels create tension and predict dissolution
   - In-school status as potential escape hatch
   - Alignment vs. misalignment across the team

4. **Team Size and Structure**
   - Solo founders: higher risk but faster decisions
   - Two-person teams: often ideal (low coordination, mutual accountability)
   - Three-person teams: can work well with clear differentiation
   - Four+ founders: requires unusual justification or signals difficulty saying no

5. **Geographic Considerations** (from `city`)
   - Co-located teams generally execute better in early stages
   - Distributed teams face coordination challenges
   - Location in startup ecosystems provides network advantages

6. **Chemistry and History Signals**
   - Evidence of prior working relationships (same companies in work_history)
   - Complementary backgrounds suggesting intentional team formation
   - Diverse perspectives vs. echo chamber composition

**Key Differentiators**:
- Strong: Clear role differentiation, healthy equity distribution, universal full-time commitment, complementary skills, co-location or strong remote rationale
- Weak: All founders with same skillset, equity suggesting dysfunction, mixed commitment, obvious gaps (no technical founder for technical product), fragmented geography without justification

**Response Structure**: Present all founder groups, ask evaluator to select the ONE team with the healthiest composition and dynamics.

---

## Task 5: Commitment and Skin in the Game Assessment

**Purpose**: Evaluate which founding team demonstrates the deepest commitment and most skin in the game—evidence they've burned the boats.

**What This Task Must Evaluate**:

The task presents all founder groups and asks the evaluator to identify which team shows the strongest commitment by examining:

1. **Explicit Commitment Signals**
   - `commit_exclusively`: Is every founder true? Any false is concerning
   - `in_school`: Current students have ready exit paths
   - Alignment across the team matters as much as individual commitment

2. **Sacrifice Evidence from Work History**
   - Left stable, well-paying positions? (sacrifice of security = strong signal)
   - Left prestigious employers? (gave up status and trajectory)
   - Left mid-career vs. between jobs? (harder sacrifice = stronger signal)
   - Previously worked at startups? (eyes-open commitment, knows what they're getting into)

3. **Persistence and Staying Power**
   - Length of employment at previous roles (do they stick with things?)
   - Career trajectory: continuous growth vs. job-hopping
   - Evidence of seeing things through vs. pattern of abandonment
   - Previous entrepreneurial attempts: did they persist through difficulty?

4. **Life Stage and Opportunity Cost**
   - Age as context (younger = less to lose financially but less experience; older = more opportunity cost but more resources)
   - Evidence of family obligations that compete for attention (inferred carefully)
   - Financial runway signals from work history (can they sustain without salary?)

5. **Team-Level Commitment Coherence**
   - Is commitment uniform across the team?
   - Is there a "weak link" who might pull others away?
   - Does the team have collective skin in the game (previous joint ventures, shared sacrifice)?

6. **Red Flags**
   - Part-time commitment from any founder
   - Current employment not clearly ended
   - School as active backup plan
   - Work history suggesting flight risk
   - No evidence of sacrifice or risk-taking
   - Founders who joined for equity without real commitment

**Key Differentiators**:
- Strong: Universal `commit_exclusively: true`, founders who left lucrative positions, prior entrepreneurial experience, evidence of irreversible decisions, persistence in work history
- Weak: Any part-time founders, in-school with no intention to leave, no evidence of sacrifice, job-hopping history, mixed commitment levels across team

**Response Structure**: Present all founder groups, ask evaluator to select the ONE team with the deepest commitment and most skin in the game.

---

## Implementation Notes

### Task Structure

Each task follows the pattern established in the `upside-potential-ranker` example:

1. **System Message**: Detailed evaluation criteria for the specific dimension
2. **User Message**: Formatted presentation of ALL founder groups with their complete data
3. **Responses**: Dynamic list of "TEAM X has the strongest [dimension]" for each team
4. **Output**: The raw scores from the model's probability distribution across responses

### Data Formatting

Each founder group must be formatted to show:
- Team number/identifier
- For each founder in the group:
  - Name, role, equity percentage
  - Technical founder status, commitment status, school status
  - Education summary
  - Work history summary
  - `hacked_system`, `impressive_thing`, `built_things`, `accolades` responses

### Output Aggregation

The five tasks produce five probability distributions. The final output combines these distributions, with each task contributing to the overall assessment of founder group quality. The aggregation recognizes that:

- A fatal flaw in commitment can sink an otherwise strong team
- Technical capability is especially important for technology ventures
- Exceptional capability evidence provides confidence in execution
- Resourcefulness predicts ability to navigate inevitable obstacles
- Team dynamics determine whether individual strengths compound or conflict

### Comparative Framing

Unlike absolute scoring, these tasks are inherently comparative. A team that would be "strong" in isolation might be "weakest" in a competitive set. Each task must calibrate based on the specific comparison group presented.
