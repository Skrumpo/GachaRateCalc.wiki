### Gacha Rate Calculator
This is a simple Gacha Rate Calculator that accounts for pity. It was created for PixelHeros, but it should work on any basic Gacha with a pity system.

### The Math

#### General Formula

To calculate the percentage pull rate with a pity system, you need to consider both the probability of pulling a unit naturally and the guaranteed pull due to the pity system.
##### Notation

    **Pbase**​: Base pull probability per pull (e.g., 0.008 for 0.8%).
    pp: Number of pulls until pity.
    PeffectivePeffective​: Effective pull rate considering the pity system.

##### Step-by-Step Calculation

    Calculate the Probability of Not Pulling a Unit in One Attempt:
    Pfail=1−Pbase

    Probability of Not Pulling a Unit in kk Consecutive Attempts:
    Pfail, k=(1−Pbase)k

    Calculate the Probability of Pulling a Unit Within pp Pulls (Including Pity):
    Ppull, p=1−(1−Pbase)p
        This represents the probability of pulling a unit naturally within pp pulls.
        The complementary probability accounts for the pity pull.

    Calculate the Effective Pull Rate:
        The effective pull rate per pull with pity is a combination of natural pulls and pity pulls.
    Peffective=1−(1−Pbase)pp
    Peffective​=p1−(1−Pbase​)p​
        Here, 1−(1−Pbase)p1−(1−Pbase​)p is the probability of pulling a unit at least once in pp pulls, which includes the pity system’s effect.

### Final Formula
Effective Pull Rate=1−(1−Pbase)pp
Effective Pull Rate=p1−(1−Pbase​)p​

    Multiply by 100 to convert this to a percentage.