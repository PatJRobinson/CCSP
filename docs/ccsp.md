# CCSP 

Stands for "Cook, climb, stretch and plan".

It's a general/multi-purpose structrue. Like a building. I think of it like stonehenge, for some reason.

Basically, it's a repeatable set of phases by which to manage time and everything that needs doing in that time. 

Can't live without eating; can't live healthily without excercise - in my case, climbing; everybody should stretch; and what's left is to plan all the other little bits that just have to happen, somehow. I'm not talking about events or formal commitments, calendars do just fine for that. But calendars are like data on-disk; CCSP is for managing the RAM.

Why this, why now? Well, "plan my day" type planners have a fatal flaw: many things worth doing take more than one day. Which leaves coupling between the days. Daily coupling is stressful to manage: CCSP is to let you breathe. Here, we define a variable, `p`, which is the period over which the cycle takes place. I propose the default value to be `3 days`. For example:

```
CCSP day
- Cook: make something to feed you for 3 days. You will already have sourced the ingredients and planned the recipe, from the previous iteration.
- Climb: go climbing
- Stretch: little stretch before and after climbing
- Plan: what needs getting done over the next 3 days? Plan that now, including what you need to cook in the next iteration.
```

One of the most benefitial features of CCSP is that it is very flexible to work around your current workload, mood, and stress level. If you're stressed or busy or ill, make something simple like a dhal or pasta. Plan the odd jobs that don't require much effort. On the other hand, if you're wide open and raring to go, have a look in the recipe book, and think about how to tackle the next stint of a project.

Of course, we haven't eliminated inter-iteration coupling. But by varying `p`, we can control how much resources the management of that coupling takes. The bigger the value, the more efficient we get, but the more time lag between planning.

And importantly, it gives your energy - when you have it - somewhere to go. And it protects you, when you don't.

## Skill design

I want to make a skill for CCSP. It should be interactive, and simple. i'd go:

`$ccsp new iteration let's go`

and it would walk through the steps.

It would write documents to `.ccsp` recording all the information.

Importantly, this information is volatile. Next interation, it's gone. Hard drive corruption? gone. Nothing i can't afford to lose goes through ccsp. That information goes elsewhere.
