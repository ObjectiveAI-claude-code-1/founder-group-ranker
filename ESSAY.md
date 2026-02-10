# Founder Group Ranker: A Philosophy of Team Evaluation

## Overview

The Founder Group Ranker is a vector function designed to compare founding teams and produce a probability distribution representing their relative quality. Unlike evaluating startup ideas—where the focus is on market dynamics, innovation, and business model viability—this function evaluates the *people* behind the venture. It seeks to answer a deceptively simple question: **Which founding team is most likely to succeed?**

This is not a question about ideas. The best idea in the wrong hands will fail. A mediocre idea in extraordinary hands will pivot, iterate, and eventually find its way to something remarkable. As the venture capital adage goes: "Bet on the jockey, not the horse."

## The Nature of the Input

The function receives arrays of founder groups, where each group represents a complete founding team. Each founder within a group is described by structured data:

- **Demographics**: Name, age, gender, city
- **Role and Commitment**: Role title, equity percentage, technical founder status, school status, exclusive commitment flag
- **Background**: Education history, work experience
- **Narrative Evidence**: Responses to open-ended questions about hacking systems, impressive accomplishments, things they've built, and accolades received

This rich input structure reflects a fundamental truth about founder evaluation: it requires both objective signals (education, work history, equity distribution) and subjective interpretation (what does their answer about "hacking the system" reveal about their character?).

## The Five Pillars of Evaluation

The specification mandates five evaluation dimensions. Each represents a distinct aspect of what makes founding teams exceptional.

---

### 1. Technical Capability and Builder Identity

**The Core Question**: Can this team actually build what they're proposing?

In the earliest stages of a startup, the ability to build is everything. Ideas are cheap; execution is scarce. A team that can ship product—quickly, iteratively, and with quality—has a massive advantage over teams dependent on outsourced development or future hires.

**What We Evaluate**:

- **Presence of Technical Founders**: Is there at least one founder marked as `technical_founder: true`? A team without any technical co-founder faces an immediate credibility gap for technology-based ventures.

- **Evidence from `built_things`**: This field is the proof. Not what they *could* build or *plan* to build, but what they *have* built. We look for:
  - Specificity over vagueness ("Built a recommendation engine processing 10M events/day" vs. "Made some apps")
  - Completion over abandonment (shipped products, not half-finished side projects)
  - Complexity proportionate to claims (if they claim AI expertise, have they built AI systems?)
  - Scale achieved (personal toy vs. production system with users)

- **Builder Identity**: Beyond mere capability, we seek evidence that building is *who they are*. The best technical founders don't just code for work—they've been building since childhood. They have side projects that reveal curiosity and passion beyond professional requirements.

**What Distinguishes Excellence**:

Strong teams have technical founders who have shipped multiple products, demonstrate mastery across the stack, and show evidence of having solved hard problems. They build instinctively, not just professionally.

Weak teams may have "technical" founders whose experience is limited to maintaining existing systems, who haven't shipped independent projects, or whose `built_things` responses are vague and unverifiable.

---

### 2. Evidence of Exceptional Capability

**The Core Question**: Has this person accomplished things that reveal they operate at a different level?

Exceptional founders have often revealed their exceptionality *before* starting their current venture. Past performance predicts future performance—not perfectly, but meaningfully.

**What We Evaluate**:

- **Quality of `impressive_thing` Responses**: This is perhaps the most revealing field. What does the founder consider their most impressive accomplishment? We analyze:
  - **Ambition Level**: Did they attempt something hard, or something comfortable?
  - **Achievement vs. Credential**: Building a successful product from nothing is more impressive than getting into a prestigious school (which required merely being selected)
  - **Role Clarity**: Were they the driver or a participant? "Led the team that..." vs. "Was part of a group that..."
  - **Outcome Specificity**: Vague claims ("Made a difference") vs. concrete impact ("Grew revenue 300% in 18 months")
  - **Self-Awareness**: What they choose to highlight reveals their values and self-perception

- **Quality of `accolades` Responses**: External recognition provides social proof of exceptionality:
  - **Selectivity**: Winning a highly competitive award vs. participation certificates
  - **Domain Relevance**: Accolades in their current field of entrepreneurship
  - **Recency**: Recent recognition vs. ancient achievements
  - **Source Credibility**: Recognition from respected institutions vs. unknown entities

**What Distinguishes Excellence**:

The truly exceptional have accomplished things that make evaluators pause and think, "How did they do that?" Their impressive things often involve:
- Achieving outsized results at young ages
- Creating something from nothing
- Overcoming significant obstacles
- Earning recognition from highly selective sources
- Demonstrating unusual levels of drive, creativity, or skill

Weak candidates have impressive things that are actually ordinary: getting a degree, holding a job, completing standard requirements. Or they confuse effort ("Worked really hard") with achievement.

---

### 3. Resourcefulness and Unconventional Thinking

**The Core Question**: When faced with obstacles, does this person find creative ways around them?

The startup journey is an endless series of obstacles. Resources are always constrained. The conventional path is usually unavailable. Success requires finding angles others don't see, bending rules without breaking them, and accomplishing things that "shouldn't" be possible.

**What We Evaluate**:

- **Quality of `hacked_system` Responses**: This field directly probes for evidence of resourcefulness and unconventional thinking:
  - **Genuine Cleverness**: Did they find a real loophole or arbitrage opportunity?
  - **Ethical Boundary Awareness**: Cleverness within ethical bounds vs. crossing lines
  - **Scale of Impact**: Minor optimization vs. game-changing insight
  - **Difficulty of Discovery**: Obvious hack vs. insight requiring unusual thinking
  - **Willingness to Challenge Norms**: Comfort with operating outside standard paths

**Understanding the Spirit of the Question**:

"Hacked the system" is not about malicious hacking or unethical behavior. It's about recognizing that systems have inefficiencies, that rules often have gaps, that conventional paths are not the only paths. The best founders see angles others miss.

Examples of positive signals:
- Negotiating a deal that seemed impossible
- Finding a growth channel competitors overlooked
- Getting access to resources without conventional credentials
- Creating leverage from unexpected sources
- Identifying arbitrage opportunities (information, attention, talent, pricing)

Examples of weak signals:
- Cannot think of any examples (suggests conventional thinking)
- Examples that are actually just "working hard"
- Examples involving actual unethical behavior
- Examples that reveal luck rather than insight

**What Distinguishes Excellence**:

Exceptional responses to this question reveal founders who:
- Think in systems and see how they can be influenced
- Are comfortable operating outside conventional paths
- Have a track record of getting outsized results from limited resources
- Demonstrate creativity applied to real-world problems
- Show healthy disrespect for "the way things are done"

---

### 4. Team Composition and Dynamics

**The Core Question**: Is this team greater than the sum of its parts?

Even exceptional individuals can form dysfunctional teams. The best founding teams have complementary skills, healthy dynamics, and structural foundations that enable long-term collaboration.

**What We Evaluate**:

- **Skill Complementarity**: 
  - Do founders cover the essential bases (building, selling, domain expertise)?
  - Is there overlap that creates redundancy, or gaps that create vulnerability?
  - Are technical and non-technical skills balanced appropriately for the venture type?

- **Equity Distribution** (from `percent_equity`):
  Equity distribution is a powerful signal about team dynamics:
  - **Roughly Equal Splits** (within 10-20% variance): Suggests mutual respect and expectation of equal contribution
  - **Highly Unequal Splits**: May indicate one dominant founder with supporting players—not necessarily bad, but different dynamics
  - **Very Small Stakes for Co-founders**: Warning sign—either founders don't value the other's contribution, or someone negotiated poorly (both concerning)
  - **Absence of Technical Founder Equity**: If the technical founder has significantly less equity, suggests the team may not understand what's required to build

- **Commitment Signals** (from `commit_exclusively` and `in_school`):
  - Are all founders committing exclusively? Mixed commitment levels create tension
  - If founders are in school, is this a weekend project or a serious venture?
  - Misaligned commitment levels often predict team dissolution

- **Team Size and Composition**:
  - Solo founders face higher risk but can move faster
  - Two-person teams are often ideal (low coordination cost, mutual accountability)
  - Larger founding teams (4+) suggest either an unusually capital-intensive venture or difficulty saying no to co-founders

- **Geographic Distribution** (from `city`):
  - Co-located teams generally execute better in early stages
  - Distributed founding teams face coordination challenges
  - Location in startup ecosystems (SF, NYC, etc.) provides network advantages

**What Distinguishes Excellence**:

The best teams have:
- Clear role differentiation with minimal overlap
- Equity splits that reflect genuine value contributions
- Universal full-time commitment
- Prior working relationships or strong evidence of chemistry
- Composition that matches the venture's requirements (technical venture = strong technical presence)

Concerning patterns include:
- All founders with the same skill set (three MBAs, three engineers)
- Equity distributions suggesting unclear or contentious negotiations
- Mixed commitment levels
- No clear leader or too many leaders
- Obvious gaps (no technical founder for a technical product)

---

### 5. Commitment and Skin in the Game

**The Core Question**: Have these founders burned the boats?

Startups require total commitment. The journey will be harder than anticipated, take longer than expected, and demand sacrifices that seem unreasonable. Founders who maintain safety nets often retreat to them when difficulty arrives.

**What We Evaluate**:

- **Exclusive Commitment Flag** (`commit_exclusively`):
  - `true` is the baseline expectation
  - `false` is a significant concern—what else has their attention?

- **School Status** (`in_school`):
  - Current students have a ready-made exit path (just finish the degree)
  - Dropped out to pursue the venture = maximum commitment
  - Graduated and starting = standard commitment
  - Still in school = commitment question mark

- **Work History Evidence**:
  - Have they left stable, well-paying jobs? (sacrifice of security)
  - Have they worked at startups before? (eyes-open commitment)
  - Career trajectory interrupted or continuous? (willingness to take risk)
  - Length of employment at previous roles (staying power vs. flightiness)

- **Life Stage Signals** (inferred from `age` and other factors):
  - Younger founders may have less to lose financially but less to offer in experience
  - Older founders have more opportunity cost but often more resources and networks
  - Family obligations (inferred) affect available commitment capacity

**What Distinguishes Excellence**:

Maximum commitment looks like:
- All founders marked `commit_exclusively: true`
- Founders who left lucrative positions (not unemployed, not between jobs)
- Prior entrepreneurial attempts (they know what they're getting into)
- Evidence of having made irreversible decisions to pursue this venture

Concerning patterns:
- Part-time commitment from any founder
- Founders who haven't left their day jobs
- School as an active backup plan
- Work history suggesting job-hopping or lack of persistence
- No evidence of sacrifice or risk-taking

---

## The Challenge of Comparative Evaluation

Unlike scoring a single team in isolation, this function must *compare* teams and produce a probability distribution. This comparative framing requires understanding that:

1. **All Evaluation is Relative**: A "good" team in absolute terms may be the weakest in a competitive set. The function must calibrate based on the specific comparison group.

2. **No Perfect Team Exists**: Even the strongest team will have weaknesses. The question is whether strengths outweigh weaknesses relative to alternatives.

3. **Different Ventures Need Different Teams**: A hardware startup needs different founder qualities than a social app. The function should evaluate team-venture fit, not just abstract team quality.

4. **Probability Distributions, Not Rankings**: The output is a probability distribution, reflecting uncertainty. A 60/40 distribution between two teams indicates meaningful preference with substantial uncertainty. A 95/5 distribution indicates high confidence in superiority.

---

## Philosophical Considerations

### The Credential Trap

There's a temptation to over-weight credentials—prestigious universities, famous employers, impressive titles. But credentials are lagging indicators. They tell us about past selection processes, not about future capability. The function must look through credentials to evidence of actual capability.

### The Narrative Question

Much of the signal comes from open-ended narrative fields (`hacked_system`, `impressive_thing`, `built_things`, `accolades`). Evaluating these requires:
- Reading for specificity over vagueness
- Distinguishing genuine insight from rehearsed responses
- Recognizing that writing quality itself is a signal
- Understanding cultural contexts that affect self-presentation

### The Diversity of Successful Founders

There is no single archetype of successful founders. Some are young and inexperienced but extraordinarily driven. Others are older, with deep domain expertise and extensive networks. Some are introverted builders; others are charismatic salespeople. The function must recognize multiple paths to excellence rather than enforcing a single template.

### Humility About Prediction

Predicting founder success is inherently uncertain. Many successful founders would have been rejected by any systematic evaluation. The function provides probabilistic assessments, not definitive judgments. It augments human decision-making rather than replacing it.

---

## The Five Tasks

The function will implement five tasks, each focusing on one of the evaluation dimensions:

1. **Technical Capability and Builder Identity Assessment**: Evaluates the presence and quality of technical founders, evidence of building, and the depth of technical capability across the team.

2. **Exceptional Capability Assessment**: Analyzes the `impressive_thing` and `accolades` fields to identify evidence of extraordinary past performance and potential.

3. **Resourcefulness and Unconventional Thinking Assessment**: Examines the `hacked_system` responses to evaluate creative problem-solving, systems thinking, and willingness to operate unconventionally.

4. **Team Composition and Dynamics Assessment**: Evaluates complementary skills, equity distribution, commitment alignment, and structural team health.

5. **Holistic Commitment and Skin in the Game Assessment**: Synthesizes commitment signals from work history, school status, exclusive commitment flags, and evidence of sacrifice to assess overall team dedication.

Each task will produce a probability distribution across the founder groups, which will be aggregated to form the final output. The aggregation will weight these dimensions to reflect their relative importance in predicting founder success, while allowing the holistic assessment to capture emergent qualities that individual dimensions might miss.

---

## Conclusion

The Founder Group Ranker embodies a philosophy that the people behind a venture matter as much or more than the idea itself. By systematically evaluating technical capability, exceptional past performance, resourcefulness, team dynamics, and commitment, the function provides a structured approach to one of the most important and difficult questions in venture investing: Which team should we back?

The function acknowledges the inherent uncertainty in this prediction while providing rigorous comparative analysis. It looks for the evidence that separates teams who will persist through difficulty and eventually find their way to success from those who will give up, fall apart, or simply execute poorly.

In the end, great founders share certain qualities: they build, they've accomplished remarkable things before, they think creatively and unconventionally, they form functional and complementary teams, and they commit fully to the journey. The Founder Group Ranker seeks to identify these qualities and compare them across teams, providing a probability distribution that reflects relative confidence in each team's potential for success.
