<h2 align="center">Objective: To introduce systems engineering.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [What is Systems Engineering](#what-is-systems-engineering)
  - [Purpose of SE](#purpose-of-se)

# Prerequisites
To understand this page, you need to have a somewhat significant amount of engineering experience. At least 1 year on this team would be ideal, but a few years of some engineering project(s) elsewhere might suffice.

> Note: This team is not some incredible engineering machine, but we actively use SE, so those on the team for a year have some exposure to SE. That's why I believe it to be easier for them to understand this content.

Systems engineering (SE) is a step above traditional engineering (mechanical, electrical, software, etc.). It may be taught in graduate school, but systems engineers (SEs) typically have a decade or more of traditional engineering industry experience. *None* of us are expert systems engineers.

As such, understand that this guide, written by your fellow team members, is a case of the blind leading the blind. We are doing our best to accelerate your SE ability but take nothing here as gospel.

# What is Systems Engineering?
Not to be ornery, but SE is all about engineering a system.

Often, SEs get a technical project and are in charge of making it happen. We (SEs) don't know what the system will be, or exactly what it'll look like. We make no assertions of the techniques or materials used. Black boxes.

What we do know is what the customer (in our case NASA) wants. In our case, we know that they want some kind of robot. The objective changes year-to-year, so I'll just use the 2023–2024 objective (to build a regolith-based berm aka a pile of moon dust). So we know that they want some way for a machine to be on the moon and construct these berms. Ideally, it would be autonomous, such that no human need to watch over such a mundane task. It would also be preferable if it could operate for a significant duration without maintenance, to further decrease human dependency. What does this tell us about our final system? *Think*.

So we get these rules from NASA in a rulebook that we call the Guidebook. In SE-land, we call those *requirements*. These are things that the system *must* do, comply with, minimize, maximize, or whatever.

Our customer does not deliver us these requirements how we'd like them, so of course we convert them to our preferred format. Almost certainly, our customer (unknowingly) delivers us requirements that are invalid, incomplete, incoherent, and/or inconsistent. In other words, they don't tell us everything that we need to know about our system.

So we ask them for clarification, but often we must use our best judgment to fill in these gaps. We use a variety of tools to ensure that we haven't forgotten anything. This forms our system requirements, which we *review* at our System Requirements Review (SRR). This is just a meeting where everyone on the team (and hopefully some smart people not on the team) gets together and does their best to ensure the system requirements are valid, complete, coherent, and consistent.

We have begun to get an idea of what the system will look like to meet these requirements (i.e. a scoop, a bucket elevator, etc.), and now we break it down into its components. We use our SE toolkit to determine what is an electrical problem, what is going to be handled by software, etc. These subsystems all get their own set of requirements. This process continues until we have decomposed and defined to a level of detail that we find acceptable.

Notice that we (SEs) do a significant (~30%) of the design ("D"esign) for a project, so we do know the gist, but at a high level *only*.

We then transition the project to the traditional engineers (which is, of course, to ourselves). The system is fully designed (about 90%). We then conduct another review of this final design. The goal is to ensure that we won't have any redesigns (or re"D"esigns). Once we correct any issues, we begin manufacturing and assembly.

As entities of the system hierarchy begin to be put together, we (SEs) test them to be sure that we got what we needed. For example, a beam that needs to support 100 lbs of force but cannot will likely cause the robot to break. In this way, we (SEs) do our best to confirm that we (Astrobotics team members) are not putting a bad piece into our (Astro team members) system.

Once the system is fully assembled, it is of course tested, just like all of its entities were (to be clear, this includes subsystems).

## Purpose of SE
I think the easiest way to understand the purpose of SE is with the following analogy:
<details>
    <summary>Analogy</summary>

Suppose that you are lost in a forest with 4 others. You are elected leader to help the group get back to civilization. You might distribute jobs (look for water, collect firewood, etc.) and help anyone if needed. When everyone returns, you coordinate using the materials to survive the night. That is management.

While they're doing their jobs, you climb a tree to get a lay of the land. You see an open field and spot a town next to it. So you gather everyone and begin to walk to that town. You can either take the direct path through the forest (Option 1) or the longer route through the field (Option 2). What path do you take?

![SE analogy image](https://github.com/user-attachments/assets/54354fa6-2a9f-4146-81cf-130d22070e01)

<details>
    <summary>Option 1</summary>

You choose the direct path, as it is the shortest, so it's probably the fastest.

You bushwhack your way toward the town, run into a bear, a tiger, and get stuck at a dangerously fast-moving and deep river! You spend a long unanticipated time limping around trying to find some way to get to your destination.

Eventually, exhausted and injured, you make it. How unlucky!
***
</details>

<details>
    <summary>Option 2</summary>

You choose the indirect path. You choose to take a little bit longer to walk around the forest and into the open field. You almost step on a snake, but other than that the journey is smooth. Eventually, you make it.
***
</details>

<details>
    <summary>Explanation</summary>

SE is obviously represented by Option 2. SEs accept that they cannot make it as fast as a direct path if everything goes perfectly, but they *greatly* decrease their risk of unexpected surprises (in this case, because there's so much more visibility in a field than in a forest). Of course, you may get unlucky and still stumble on some (like the snake), but in the end, they get to the town quicker, with more energy, and all in one piece.

The analogy breaks down a little with the snake because SEs prepare for surprises, so they handle surprises better than traditional engineers. In the analogy, Option 2 would have made a plan for what to do if they ran into a snake before departing.

> Note: The comment about being unlucky in Option 1 was sarcastic. If you've ever done a big engineering project, you've run into major unexpected issues.
***
</details>

***
</details>

SE takes additional time in the beginning as well as near the end of a project. It raises the "floor." That is, the minimum possible time to complete increases. In turn, it greatly reduces the "ceiling," or the maximum possible time to complete decreases.

We choose this tradeoff because the time invested is so small compared with the time saved. It is almost a 100% guarantee that a project will be completed *significantly* faster when using SE (properly).

