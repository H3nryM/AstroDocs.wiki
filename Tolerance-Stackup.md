<h2 align="center">Objective: To provide a documentation page template.</h>

***
# In progress
### Contents
- [Prerequisites](#prerequisites)
- [Content](#no-spaces-in-tag)

# Prerequisites
To understand the content on this page, you should know how to
- Read

# Tolerance Stack Up

## Overview
Tolerance stack up refers to the cumulative effect of individual part tolerances in an assembly. It ensures that the final assembly meets design specifications and functions correctly. Proper tolerance stack up analysis helps in predicting and controlling the variations in the final product.

## What is Tolerance Stack Up?
Tolerance stack up is the process of adding individual tolerances of components to understand their cumulative effect on the final assembly. This analysis is crucial to ensure that all parts fit together properly and function as intended.

## Example
!Tolerance Stack Up Example
*Figure 1: Example of Tolerance Stack Up in an Assembly*

In this example, each component's tolerance is considered to ensure the final assembly meets the required specifications.

## Methods for Analysis

### Statistical Tolerance Analysis / RSS – Root Sum-Squared
Statistical Tolerance Analysis, also known as Root Sum-Squared (RSS), is a method that assumes the variations are normally distributed. It provides a more realistic estimate of the cumulative tolerance by considering the statistical distribution of individual tolerances.

#### Example
1. **Calculate the nominal value**: Sum the nominal dimensions of all components.
2. **Calculate the tolerance**: Use the formula \( T_{total} = \sqrt{T_1^2 + T_2^2 + ... + T_n^2} \) where \( T \) represents the tolerance of each component.

### Worst Case Tolerance Analysis
Worst Case Tolerance Analysis assumes that all components are at their maximum or minimum tolerance limits. This method ensures that the assembly will always meet the design requirements, but it can be overly conservative.

#### Example
1. **Create the dimension chain**: Identify the dimensions contributing to the stack up.
2. **Calculate the total nominal thickness**: Sum the nominal dimensions.
3. **Calculate the total tolerance**: Sum the individual tolerances.

## Tolerance Stacking Best Practices

### Drawings
- Ensure clear and detailed drawings with all necessary dimensions and tolerances.
- Use Geometric Dimensioning and Tolerancing (GD&T) to communicate design intent effectively.

### Understanding Machining Challenges
- Be aware of the limitations and capabilities of manufacturing processes.
- Consider the impact of machining variations on the final assembly.

### Tools for Tolerance Stacking
- Use software tools like CETOL 6 Sigma, VSA (Variation Simulation Analysis), and GEGCalculators for accurate tolerance stack up analysis.
- Leverage statistical methods and simulations to predict and control variations.

## References
- WayKen: What is Tolerance Stacking?
- Sigmetrix: What is Tolerance Stack-Up?
- SyBridge Technologies: Tolerance Stacking 101

