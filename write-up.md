# Write-up: The Daily Reflection Tree

## Design intent

The goal of this tree is to help an employee reflect at the end of the day without using free text, sentiment analysis, or an LLM at runtime. The design turns three psychological spectra into a deterministic conversation: locus of control, contribution orientation, and radius of concern. The tool does not diagnose or grade the user. It helps them notice patterns in how they interpreted the day.

I chose a warm, conversational tone because the user is likely tired after work. The questions are short and concrete, asking about moments from the day rather than abstract personality traits. Each option is fixed, but the wording avoids obvious “good” and “bad” labels. For example, an external-locus response is framed as “feel stuck because others blocked me,” which is a real workplace experience, not a moral failure.

## Axis 1: Locus — Victim vs Victor

The first axis is based on Rotter’s locus of control and Dweck’s growth mindset. I wanted the tree to surface whether the employee saw the day as something that happened to them or something they navigated. The opening mood question routes the user into either a positive/steady or heavy/messy branch, because agency looks different on good days and bad days. On a good day, the question asks what helped success happen. On a hard day, it asks what the user did when things got difficult.

The trade-off was avoiding blame. Internal locus should not mean “everything is your fault.” The reflection therefore says, “you did not control everything; you found a place to act.” This keeps the tool practical and psychologically safe.

## Axis 2: Orientation — Contribution vs Entitlement

The second axis draws from psychological entitlement and Organizational Citizenship Behavior. The questions ask whether the employee was focused on value created or value owed. I included options about recognition and fairness because these are common and legitimate workplace concerns. The tree should make entitlement visible without shaming the person for wanting fair credit.

The main design choice was to ask about interactions, not compensation or status. This makes the axis easier to reflect on daily. A person may not receive formal recognition every day, but they can notice whether they helped, taught, held back, or waited to be acknowledged.

## Axis 3: Radius — Self-Centrism vs Altrocentrism

The third axis is informed by Maslow’s self-transcendence and Batson’s perspective-taking. After the user reflects on agency and contribution, the tree widens the frame: who else was affected? This sequence is deliberate. Once someone notices their own agency, they can ask what that agency served. Once they notice contribution, they can ask who benefited.

The options progress from a narrow radius (“mostly me”) to a wider one (“team,” “colleague,” “customer or end user”). I avoided asking the user to deny their own needs. The balanced reflections recognize that a healthy employee can hold both personal pressure and other people’s needs in view.

## Branching and data structure

The tree uses JSON so the structure is readable and easy to load in any programming language. Question nodes contain fixed options. Each option records a signal and points to a known next node. Decision nodes route based on either a previous answer or the dominant tally for an axis. Reflection and summary nodes use interpolation, such as `{OPEN_MOOD.answer}` and `{axis1.dominant}`. This keeps the output deterministic while still feeling personalized.

A major trade-off was tree size. A fully personalized experience could branch much more deeply, but the assignment values readability and traceability. I kept the core path compact while still exceeding the minimum requirements: more than 25 nodes, more than 8 question nodes, multiple decision points, reflections for every axis, and a summary.

## What I would improve with more time

With more time, I would add a weekly review layer that summarizes repeated patterns across sessions without using an LLM. I would also user-test the wording with several employee personas: a new hire, a high performer feeling under-recognized, a manager under pressure, and someone recovering from conflict. Finally, I would add a small admin tool that validates the tree data, checks unreachable nodes, and visualizes all possible paths automatically.
