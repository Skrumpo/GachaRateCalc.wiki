# Gacha Rate Calculator

This is a simple Gacha Rate Calculator that accounts for pity. It was created for PixelHeros, but it should work on any basic Gacha with a pity system.

## The Math

### General Formula

To calculate the percentage pull rate with a pity system, you need to consider both the probability of pulling a unit naturally and the guaranteed pull due to the pity system.

#### Notation

- **`P_base`**: Base pull probability per pull (e.g., 0.008 for 0.8%).
- **`p`**: Number of pulls until pity.
- **`P_effective`**: Effective pull rate considering the pity system.

#### Step-by-Step Calculation

1. **Calculate the Probability of Not Pulling a Unit in One Attempt**:

    \[
    P_{\text{fail}} = 1 - P_{\text{base}}
    \]

2. **Probability of Not Pulling a Unit in `k` Consecutive Attempts**:

    \[
    P_{\text{fail, k}} = (1 - P_{\text{base}})^k
    \]

3. **Calculate the Probability of Pulling a Unit Within `p` Pulls (Including Pity)**:

    \[
    P_{\text{pull, p}} = 1 - (1 - P_{\text{base}})^p
    \]

    - This represents the probability of pulling a unit naturally within `p` pulls.
    - The complementary probability accounts for the pity pull.

4. **Calculate the Effective Pull Rate**:

    - The effective pull rate per pull with pity is a combination of natural pulls and pity pulls.

    \[
    P_{\text{effective}} = \frac{1 - (1 - P_{\text{base}})^p}{p}
    \]

    - Here, \( \frac{1 - (1 - P_{\text{base}})^p}{p} \) is the probability of pulling a unit at least once in `p` pulls, which includes the pity system’s effect.

### Final Formula

\[
\text{Effective Pull Rate} = \frac{1 - (1 - P_{\text{base}})^p}{p}
\]

- Multiply by 100 to convert this to a percentage.
