# Overview
**Multiplier Milestones** are a more complex feature that boosts Multipliers. It takes each [[Multiplier|Multipliers]] owned and multiplies them based on their amount.
## Formula
The way that Multiplier Milestones calculate [[Multiplier|Multipliers]] efficiency is determined by the Milestone's rate and boost. Its rate means how much of a [[Multiplier|Multipliers]] is required to earn a Multiplier Milestone, and its boost is the multiplicatively stacking multiplier to all [[Multipliers]].
So, mathematically: it's simply _[MilestoneBoost]^(floor([MultiplierAmount]/[MilestoneRate]))_ for each [[Multiplier|Multipliers]].