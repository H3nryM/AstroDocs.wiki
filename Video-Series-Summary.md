<h2 align="center">Objective: To provide a documentation page template.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [FYI](#fyi)
- [Systems Engineering and the Project Life Cycle](#systems-engineering-and-the-project-life-cycle)
  - [Why listen to this series?](#why-listen-to-this-series)
  - [Types of engineers](#types-of-engineers)
    - [Traditional disciplines](#traditional-disciplines)
    - [Specialists](#specialists)
    - [Systems engineers](#systems-engineers)
  - [Important SE concepts](#important-se-concepts)
  - [The Project Life Cycle](#the-project-life-cycle)
- [The Central Elements of Project Management](#the-central-elements-of-project-management)
  - [The triad of PM](#the-triad-of-pm)
    - [How to manage the triad](#how-to-manage-the-triad)
    - [Schedule](#schedule)
    - [Budget](#budget)
    - [Technical performance](#technical-performance)
  - [Common sense for PM](#common-sense-for-pm)
- [How to Use Requirements](#how-to-use-requirements)
  - [Why we use requirements](#why-we-use-requirements)
  - [Where to get requirements](#where-to-get-requirements)
  - [What makes a good requirement](#what-makes-a-good-requirement)
    - [Requirement writing requirements](#requirement-writing-requirements)
  - [Example derivation of requirements](#example-derivation-of-requirements)
- [How to Conduct a Review](#how-to-conduct-a-review)
- [Systems Design vs Engineering Design](#systems-design-vs-engineering-design)
- [The Central Role of the Systems Hierarchy](#the-central-role-of-the-systems-hierarchy)
- [The Riskiest Part of Systems Design](#the-riskiest-part-of-systems-design)
- [Concept of Operations](#concept-of-operations)
- [Using Trade Studies to Make Systems Decisions](#using-trade-studies-to-make-systems-decisions)
- [Integrating Reliability, Safety, and Other Specialties](#integrating-reliability-safety-and-other-specialties)
- [Verification](#verification)

# Prerequisites
To understand the content on this page, you should have read the [[SE Overview]] Wiki.

Why? When I first watched the videos, a lot of it didn't stick. More bluntly—I thought they were stupid. When I revisted them after *doing* SE for a year, I was like wow these are so useful, why didn't I give them credit?

I think I needed a primer to understand why this stuff is useful and some context as to what everything is. Hopefully, the [[SE Overview]] Wiki accomplishes that for you. If not—if you find yourself thinking that a particular video was a waste of time—you can try reaching out to the leadership team. If you're on the leadership team, try asking your team lead. If you're the team lead, I would recommend bringing it up with your faculty advisor. Hopefully, they can help you get meaning from them. And maybe then you can improve our SE documentation for the next person :)

# FYI
Here is [the video series](https://www.youtube.com/playlist?list=PLEo3m7RSC7BtSdcf73ovw8tKj0Xce6YFD) that these notes are based on.

I've watched [the entire series](https://www.youtube.com/playlist?list=PLStC43yAV6zRhiTcHM4x5pF1e-ODXs2Ht) a few times, so I can promise you that a lot of it feels repetitive, boring, obvious, or useless. Still, I feel that there is a lot of value in each one.

[Systems Engineering and the Project Life Cycle](#systems-engineering-and-the-project-life-cycle) and [Systems Design vs Engineering Design](#systems-design-vs-engineering-design) were selected as the most critical for all team members by a previous team lead, Thomas Giattino.

> Note: This page is a summary of the video series. It is not a place to inject personal opinion, though anecdotes to guide understanding are used.

# Systems Engineering and the Project Life Cycle
## Why listen to this series?
The series was made in conjunction with the Systems Engineering judges at NASA. The presentation was made by Mark Powell, who is a longtime (and quite successful) systems engineer and professor of SE. He is still working with NASA on the SE part of the competition as of 2024.

## Types of engineers
### Traditional disciplines
Mechanical, electrical, aerospace, civil, chemical, software, etc.
- All solve problems within their domain (i.e. mechanical engineers solve mechanical problems).
- Taught to get to a point solution very quickly (and are quite good at this)
  - If you don't know what point solution means, please [Google it](https://www.google.com/search?q=point+solution+meaning&sca_esv=b3f599f2fec3adbb&sca_upv=1&ei=dt9wZu2-NIvz0PEP2c6z8A4&ved=0ahUKEwjt0a3u_OOGAxWLOTQIHVnnDO4Q4dUDCBA&uact=5&oq=point+solution+meaning&gs_lp=Egxnd3Mtd2l6LXNlcnAiFnBvaW50IHNvbHV0aW9uIG1lYW5pbmcyCxAAGIAEGJECGIoFMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeMgYQABgWGB4yCBAAGBYYChgeMggQABgWGAoYHjIIEAAYFhgeGA8yCBAAGBYYHhgPMggQABgWGB4YD0i_EVD6BVjfEHACeAGQAQCYAXmgAc4FqgEDNy4xuAEDyAEA-AEBmAIJoAKGBcICChAAGLADGNYEGEeYAwCIBgGQBgiSBwM3LjKgB58z&sclient=gws-wiz-serp), [ask ChatGPT](https://chatgpt.com/), whatever. This goes for any term, really, assuming you want to learn the material.

### Specialists
Reliability, availability, maintainability, sustainability, survivability, serviceability, manufacturability, transportability, safety, logistics, etc.

> Note: These are often referred to as the "ilities"

This is usually learned in graduate school, and most of the ilities are closely interrelated. Almost all manage uncertainty with probability and statistics.

Like traditional engineers, specialists get to a point solution quickly.

### Systems engineers
Systems engineers break down complex problems into a set of simpler, single-domain problems.

They purposefully avoid point solutions to allow the expert assigned to the subproblem freedom in using their best judgment. For example, SEs would break down the complex task of building a lunar construction robot into a set of mechanical, electrical, and software problems for traditional engineers and specialists to solve.

Once the subproblems have all been solved, the SEs take back over to test that the system meets all of its requirements.

> A real experience I had of needing SE: We had a robot that needed a certain component to move between two set points. As a software engineer, I said we could easily do that with code. Just get some encoder on there and we'll use pid—it'll be no problem. A mechanical engineer said what? we don't need code, this is simple. We can just use a hard stop on each side. Well, which solution would you choose? The job of the systems engineer is to be objective and find which discipline should solve which problems, so we don't get into arguments like this one.

> Note: He presents a great illustration of this problem at around 15:00.

## Important SE concepts
SEs are "wholistic," they're always looking at the big picture or the *whole.*
The concepts are fractal (they're the same no matter how micro- or macroscopic) and holographic (they're the same no matter where they're applied)
- The process is iterative and repetitive
- Same process at every level of the system hierarchy (I recommend writing this down to come back to if you haven't yet learned what a system hierarchy is)
The development is top-down with bottoms-up integration
- This just means SEs start by breaking down the big picture and then we integrate once they have all the little pieces
SEs are disciplined in doing things most people don't like to do. Specifically, high-quality documentation is a must.
SEs are sometimes the bearer of bad news. They are honest when someone's great idea won't work.

## The Project Life Cycle
I strongly recommend looking at his V-shaped chart of the Project Life Cycle (PLC) at around 18:00.

In general, the project begins at a very high level, and as time goes on (as you travel down the V), the level of detail increases as the project is broken into increasingly smaller pieces. At PDR, the SEs hand off driving control of the project to the [Traditional disciplines](#traditional-disciplines), ***but remain working in a supporting role,*** until the full system has been integrated. Then, SEs reassume control of the project to validate the resulting system.

The level of detail changes in a discrete, not continuous, fashion. This is in conjunction with control gates (reviews). Control gates are critical for ensuring the project does not progress with inherent, high-level flaws. It is the opportunity to bring in new eyes/perspectives to spot anything the team may have missed. Control gates serve to validate that the solution is solving the correct problem, and assures consistency, completeness, and coherency. For example, control gates help teams spot conflicting requirements. This gives the team the approval they need to proceed.

The left half of the V is the Decomposition and Definition (or planning) phase. The bottom portion of the V—separated by PDR—is where we design, build, and verify each piece. The right half of the V is the Integration and Verification (or execution) phase.

# The Central Elements of Project Management
Summary

## The triad of PM
Schedule, budget, and technical performance form the triad of project management. These three are all extremely interrelated.

A baseline is the formal description of the problem space, solution space, and any parts the team has built—established by *all* of the stakeholders (this includes external reviewers). The baseline gets more detailed at each control gate.

### How to manage the triad
First, set target values at milestones (start, SRR, PDR, CDR, etc.). If we're on target, great. If we're below the target, we take corrective action. If we're above the target, we replan to take advantage.

Remember, these are all heavily dependent on one another. If one, say, cost falls behind, this will affect both others (TPMs and schedule). Thus, it would be foolish to think of one without the other two.

### Schedule
Some milestones are:
- The start of the project
  - When you begin planning the project
- The end of the project
  - Disposal
- NASA-imposed deadlines
  - Think PMP, POL, SEP, STEM, etc.
- Reviews/control gates
- Major decision points
- Each new baseline

The schedule is fundamentally a time ordering of these milestones—paired with objectives for each milestone.

**The schedule evolves over time.** It should get also more detailed over time.
- These changes usually affect cost and technical performance (remember the triad!)
- Evolves with the baseline. Schedule is part of the baseline.

Review of the schedule should be less frequently than every day but more commonly than just at control gates.

### Budget
Must estimate the total project cost at the very start to effectively schedule and plan TPMs.

**The budget evolves over time.** It grows in detail!! Are you getting it?? Everything follows the same trajectory!

Guess when you review your cost budget? As needed!! Definitely at the reviews, and sometimes more, but not too often.

Again, this is part of the baseline.

### Technical performance
Usually, some technical performance requirements are set by the competition. For example, the maximum altitude of a <=100 kg rocket. These lead to Technical Performance Measurement (TPM) targets, which may be a maximum or minimum or may be a parameter to maximize or minimize.

> Note: The ilities are included in TPMs.

These evolve over time. They grow in detail. They are reviewed at least at every control gate. TPMs are part of your baseline.

## Common sense for PM
You can manage yourself to death. You can't be perfect—rather, perfection includes *small* oversights. People can use their judgment. The key is keeping these oversights small.
- You never have enough time
- You never have enough money
- You never have enough technical ability

To do this successfully, document why you are excluding something. This helps ensure it was a conscious decision and you/others remember why the choice was made.

This means you have—at any time—your past and current plans for schedule, cost budget, and technical performance; your system hierarchy; actual performance thus far; and what happened to cause any changes. These are critical to a successful project.

**More detail does not make planning high-quality; informed decisions do.**

# How to Use Requirements
A requirement is ...

Requirements Justification

Summary obv

## Why we use requirements
## Where to get requirements
## What makes a good requirement
### Requirement writing requirements
## Example derivation of requirements

# How to Conduct a Review
# Systems Design vs Engineering Design
# The Central Role of the Systems Hierarchy
# The Riskiest Part of Systems Design
# Concept of Operations
# Using Trade Studies to Make Systems Decisions
# Integrating Reliability, Safety, and Other Specialties
# Verification
