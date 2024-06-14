Gacha Rate Calculator

This is a simple Gacha Rate Calculator that considers a pity system. It was created for PixelHeros, but it should work for any basic Gacha system with a pity mechanic.
The Math
General Formula

To calculate the percentage pull rate in a gacha game with a pity system, you need to account for both:

    The chance of pulling a unit normally.
    The guaranteed pull due to the pity system.

Notation

    P_base: The base probability of pulling a unit on any single pull. For example, if your chance is 0.8%, then P_base is 0.008.
    p: The number of pulls required to reach pity.
    P_effective: The effective pull rate considering the pity system.

Step-by-Step Calculation

    Calculate the Probability of Not Getting a Unit in One Pull:

    If the chance of getting a unit in one pull is P_base, then the chance of not getting the unit is 1 - P_base. This is because there are only two outcomes: you either get the unit or you don’t.

    java

Probability of no pull = 1 - P_base

Calculate the Probability of Not Getting a Unit in Multiple Pulls:

If you make k pulls, the chance of not getting the unit in each pull stacks up. You multiply the chance of not getting the unit for each pull:

java

Probability of no pull in k pulls = (1 - P_base)^k

Calculate the Probability of Getting a Unit Within p Pulls:

To find out the chance of getting the unit in p pulls, you subtract the chance of not getting it at all from 1:

css

Probability of pulling the unit in p pulls = 1 - (1 - P_base)^p

This takes into account both natural pulls and the guaranteed pity pull.

Calculate the Effective Pull Rate:

The effective pull rate per pull, considering the pity system, is the average chance of pulling the unit over p pulls:

css

    P_effective = (1 - (1 - P_base)^p) / p

    This formula tells us the adjusted pull rate per pull, which accounts for the effect of pity.

Final Formula

To find the effective pull rate:

css

Effective Pull Rate = (1 - (1 - P_base)^p) / p

Multiply this result by 100 to convert it to a percentage.
Simplified Explanation

To make it easier to understand:

    Initial Chance: Your base chance of getting a unit is P_base (e.g., 0.8% is written as 0.008).
    No Pull Chance: The chance of not getting a unit in a single pull is 1 - P_base.
    No Pull Over Time: If you pull multiple times, the chance of never getting the unit decreases, calculated as (1 - P_base)^k for k pulls.
    Getting the Unit: The chance of getting the unit within a set number of pulls (p), including a guaranteed pity pull, is 1 - (1 - P_base)^p.
    Effective Rate: The effective rate considering pity is (1 - (1 - P_base)^p) / p, which adjusts the pull rate per pull.

By following these steps, you can understand how your chance of pulling a unit changes when a pity system is in place.