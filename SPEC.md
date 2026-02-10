Create a vector function that ranks groups of founders (founding teams). The function compares founding teams and produces a probability distribution representing relative team quality.

Input schema:
- type: array of founder groups (each group is an array of founder objects)
- minItems: 2
- Each founder object has: name (string), age (integer), gender (string), city (string), role (string), percent_equity (integer), technical_founder (boolean), in_school (boolean), commit_exclusively (boolean), education (array), work_history (array), hacked_system (string), impressive_thing (string), built_things (string), accolades (string)

This is a vector function that outputs a probability distribution across founder groups.

Evaluate founder groups across these dimensions:
1. Technical Capability and Builder Identity - presence of technical founders, evidence from built_things field
2. Evidence of Exceptional Capability - quality of impressive_thing and accolades responses
3. Resourcefulness and Unconventional Thinking - quality of hacked_system responses
4. Team Composition and Dynamics - complementary skills, equity distribution, commitment signals
5. Commitment and Skin in the Game - work history, in_school status, commit_exclusively flags

The function should have 5 tasks. Function tasks may be mapped scalar functions or vector functions, but no mapped vector functions.

IMPORTANT:

if sub-agent function schemas differ from what you expected, try to make it work anyways

==AMENDMENT==

do NOT spawn function agents. if you have any issues with any of their schemas, simply make it work, you have no choice.

it's partially completed, do not delete anything, fix problems instead.