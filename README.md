# Founder Group Ranker

A vector function that ranks founding teams (founder groups) by their overall quality and potential for success. The function compares teams across multiple dimensions and produces a probability distribution where higher scores indicate stronger founding teams.

## Overview

This function evaluates founding teams holistically by assessing them across five key dimensions:

1. **Technical Capability and Builder Identity** - Evaluates the presence and quality of technical founders, evidence of building and shipping products, and the depth of technical expertise across the team.

2. **Exceptional Capability** - Analyzes impressive achievements, world-class recognition, and evidence of operating at a different level than typical founders.

3. **Resourcefulness and Unconventional Thinking** - Examines creative problem-solving, systems thinking, and the ability to find non-obvious paths around obstacles.

4. **Team Composition and Dynamics** - Evaluates skill complementarity, equity distribution, commitment alignment, role clarity, and team structure.

5. **Commitment and Skin in the Game** - Assesses exclusive commitment, sacrifice evidence, persistence patterns, and team-level commitment coherence.

## Input

The function accepts an object with an `items` array containing founder groups to compare:

```json
{
  "items": [
    [/* Founder objects for Team 1 */],
    [/* Founder objects for Team 2 */],
    ...
  ]
}
```

Each founder object includes:
- **Required**: `name`, `role`, `percent_equity`, `technical_founder`, `in_school`, `commit_exclusively`
- **Optional**: `age`, `gender`, `city`, `education`, `work_history`, `hacked_system`, `impressive_thing`, `built_things`, `accolades`

## Output

Returns a probability distribution (array of numbers summing to ~1) where each value represents the relative quality score for the corresponding founder group. Higher scores indicate stronger teams.

## Example

```json
{
  "items": [
    [
      {
        "name": "Alice Chen",
        "role": "CEO",
        "percent_equity": 50,
        "technical_founder": true,
        "in_school": false,
        "commit_exclusively": true,
        "education": [{"institution": "MIT", "degree": "BS", "field": "CS", "year": 2018}],
        "impressive_thing": "Built app with 100k users in college"
      },
      {
        "name": "Bob Kim",
        "role": "CTO",
        "percent_equity": 50,
        "technical_founder": true,
        "in_school": false,
        "commit_exclusively": true
      }
    ],
    [
      {
        "name": "Carol Davis",
        "role": "CEO",
        "percent_equity": 70,
        "technical_founder": false,
        "in_school": false,
        "commit_exclusively": true
      },
      {
        "name": "Dan Evans",
        "role": "CTO",
        "percent_equity": 30,
        "technical_founder": true,
        "in_school": false,
        "commit_exclusively": false
      }
    ]
  ]
}
```

Output might be: `[0.72, 0.28]` indicating Team 1 is the stronger founding team.

## Evaluation Philosophy

The function embodies the venture capital principle of "bet on the jockey, not the horse" - recognizing that the people behind a venture often matter more than the idea itself. It looks for:

- **Evidence over credentials** - What founders have actually built and accomplished matters more than degrees or prestigious employers
- **Driver vs. participant roles** - Clear ownership of outcomes indicates capability better than participation in group achievements
- **Team multiplication** - Multiple exceptional founders whose capabilities compound are preferable to solo geniuses
- **Aligned commitment** - Teams with universal full-time commitment and healthy equity distribution are more likely to persist through challenges
- **Resourcefulness patterns** - Evidence of unconventional thinking and creative problem-solving predicts ability to navigate inevitable obstacles
