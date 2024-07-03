<h2 align="center">Objective: To summarize how to best protect a circuit.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Circuit Protection](#Circuit-Protection)
  - [Introduction](#Introduction)
  - [Fuses vs Circuit Breakers](#Fuses-vs-Circuit-Breakers)
  - [TVS diodes vs Varistors vs Gas Tubes](#TVS-diodes-vs-Varistors-vs-Gas-Tubes)
  - [Other](#Other)
# Prerequisites
None
# Circuit-Protection
## Introduction
Circuit Protection is an essential part of electrical engineering, focusing on keeping your designs safe from a variety of things. Lacking good circuit protection, your design could be unreliable, accidentally fry your most expensive components, or need to be replaced anytime something unfortunate happens. Good circuit protection is not necessarily hard, and it generally takes place near the power source, so it doesn't need to be present in every tiny segment of the wider circuit.

## Fuses vs Circuit Breakers
Fuses and Circuit Breakers both fulfill the same essential function, they prevent overcurrent from frying all of your electronics. A short circuit happens somewhere else, and then current surges, which will lead to the fuses and/or circuit breakers from breaking the circuit minimizing damage and power losses. Their comparison can be found below:
Criteria | Fuses| Circuit Breakers| Notes
-- | -- | -- | -- 
What is it| Wire that burns when too much current goes through it| System that moves away conductor if too much current goes through it by electromagnetic induction| -
Cost| Dirt Cheap | Varies | -
Reaction time| Very fast | Varies with cost| Some of the more expensive circuit breakers rival fuses in terms of speed
Size| Very small | Medium-Large| This also varies with cost
Reusability| Need a replacement every time it's tripped| Has no need for replacement unless it breaks| -


## TVS diodes vs Varistors vs Gas Tubes
## Other
I suggest having a 100uF (or more depending on the power source) capacitor going from power to ground near your power source, ideally beyond other circuit protection. This capacitor's job is largely to just absorb many short term fluctuations in the power supply, to smooth it out. While not circuit protection, it is often placed near the other components so it is included here. 
