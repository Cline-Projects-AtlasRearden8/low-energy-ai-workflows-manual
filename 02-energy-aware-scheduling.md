# Energy-Aware Scheduling for Fluctuating Capacity

This chapter covers the core methodology of energy-aware scheduling — a system designed for people whose cognitive energy fluctuates daily or even hourly due to chronic illness, ADHD, or other conditions affecting executive function.

## The Fundamental Shift: From Time-Based to Energy-Based Planning

Standard productivity systems are built on the assumption that time is the primary constraint. We all have 24 hours in a day, and the goal is to use them "efficiently." But for people with chronic illness and ADHD, time is often a poor proxy for what actually matters: **available cognitive energy**.

Energy-aware scheduling makes a fundamental shift:

| Conventional Scheduling | Energy-Aware Scheduling |
|---|---|
| Tasks scheduled by deadline or urgency | Tasks scheduled by current energy level |
| To-do list contains all pending items | To-do list filtered by available energy |
| "Completing everything" is the goal | "Completing what's possible today" is the goal |
| Falling behind feels like personal failure | Energy depletion is a physiological signal, not a moral failing |
| Calendar blocks are fixed in time | Energy blocks shift based on capacity |

### Spoon Theory Integration

Spoon theory, originally developed for lupus patients, describes limited energy as a finite number of "spoons" per day. Each activity consumes one or more spoons. In this system:

- **Each day starts with a variable number of spoons** (e.g., 5-15 depending on the individual and day)
- **Each task consumes a known number of spoons** (estimated energy requirement)
- **When spoons are gone, no more tasks can be started**
- **Spoons can be "borrowed" from tomorrow at a cost** (energy debt, flare-up risk)

This manual adapts spoon theory into a practical scheduling framework without requiring you to literally count spoons.

## Energy Level Estimation Methods

Before you can schedule energy-awarely, you need a way to estimate your current energy level. Here are three methods, choose the one that feels least burdensome:

### Method 1: The 1-10 Scale (Simplest)
Each morning (or night before), rate your energy level on a scale of 1-10:
- **1-2**: Crisis/flare-up mode. Essential survival tasks only (eating, medication, basic hygiene)
- **3-4**: Very low. Light cognitive work only. May need frequent rests.
- **5-6**: Medium. Can handle 1-2 complex tasks or 3-4 simple tasks. Requires pacing.
- **7-8**: Good energy. Can tackle 3-4 complex tasks or 5-6 simple tasks.
- **9-10**: High energy. Can handle complex projects, multiple contexts, vigorous activity.

### Method 2: Physical Symptoms Check-in
Rate energy based on observable physical markers:
- Pain level (0-10 scale)
- Mental fog clarity
- Muscle fatigue level
- Sleep quality last night
- Recent exertion (physical or cognitive)

### Method 3: The "Teaspoon Test"
Before committing to a task, ask: "If I start this now, will I have enough energy for my next necessary activity (eating, medication, rest) without crashing?" If the answer is no, the task consumes too many spoons for your current state.

## Designing Your Energy-Aware Task System

Once you can estimate energy levels, you need a task system that supports energy-aware prioritization. Here's how to restructure your task management:

### Task Energy Tags

Every task should have an associated energy requirement, estimated on the same 1-10 scale or in "spoon" units. When creating tasks, estimate:

- **Energy 1-2**: Showering, taking medication, replying to one simple email
- **Energy 3-4**: Paying one bill, sending a few messages, a short walk
- **Energy 5-6**: Writing one section of a report, attending a 30-min meeting, grocery shopping
- **Energy 7-8**: Writing a full article, coding for an hour, managing complex logistics
- **Energy 9-10**: Major project work, teaching, intensive cognitive labor

### The Energy-Filtered Daily Plan

Each day, follow this routine:

1. **Check your energy level** (using your chosen method)
2. **List all pending tasks** with their energy requirements
3. **Apply the energy filter**: Only select tasks whose energy requirement ≤ your current energy level
4. **Select 1-3 essential tasks** for the day (the "must-do" list)
5. **Optional: Add 1-2 stretch tasks** if energy permits after essentials
6. **Record your energy level** and completed tasks in the evening

### Deferral Rules

Tasks that don't fit today's energy budget don't disappear — they're deferred using these principles:

- **No shame**: Deferral is not failure; it's energy management
- **Explicit deferral**: Move the task to a "later" list with a noted energy requirement
- **Regular review**: During weekly review, reassess whether deferred tasks still matter
- **Permission to drop**: Some tasks may no longer be relevant; it's OK to let them go

## Weekly and Monthly Energy Planning

Beyond daily scheduling, energy-aware systems benefit from larger-scale planning:

### Weekly Review (30 minutes, preferably a higher-energy day)

- Review all tasks carried over from previous weeks
- Estimate energy requirements anew (they may have changed)
- Identify tasks that have been deferred 3+ times — reconsider if they still matter
- Plan the next week's essential tasks, spread across energy levels
- Note any known low-energy days (appointments, flare-up predictors, etc.)

### Monthly Pattern Tracking

After 1-3 months, you may notice patterns:
- Certain days of the week consistently lower energy
- Tasks that always require more energy than expected
- Times of month when energy is typically higher (e.g., after rest, before menstruation for some)
- Effective strategies that actually helped restore energy

Use this data to:
- Adjust your energy estimation accuracy
- Plan major tasks during high-energy periods
- Build realistic expectations for low-energy periods
- Advocate for accommodations if patterns suggest systemic issues

## Integrating Local LLMs for Energy Planning

If you have a local LLM set up (Ollama, text-generation-webui, etc.), it can assist with energy-aware planning in these ways:

### Energy Level Estimation Prompt
```
Given these physical and cognitive symptoms: [describe symptoms], 
and considering I [did/ didn't] get good sleep last night, 
and [did/ didn't] engage in [exertional activity] yesterday, 
estimate my cognitive energy level today on a 1-10 scale. 
Also suggest 3 tasks I could realistically accomplish at that energy level.
```

### Task Breakdown Assistance
When you have a large task that feels overwhelming:
```
I have this large task: [describe task]. Given my current energy level of [X], 
break this down into the smallest possible sub-tasks that each require energy 
level [Y or less]. Focus on the next actionable step only.
```

### Evening Reflection Prompt
```
Today I had energy level [X]. I completed [tasks]. I felt [emotion/energy state] 
afterward. For tomorrow, given similar conditions, suggest a realistic essential task list.
```

**Important**: All AI assistance runs locally with no data leaving your device. Your energy data and task descriptions remain on your machine.

## Energy-Aware Anti-Patterns to Watch

### Destructive Patterns

- **Pre-crash overproductivity**: "I have good energy today, so I'll do ALL THE THINGS," followed by a crash that sets back progress for days.
- **Energy guessing without checking**: Assuming you know your energy level without actually estimating, leading to repeated overcommitment.
- **Comparing to past "normal"**: Planning tasks based on energy levels you had before illness, leading to chronic guilt and disappointment.
- **The "one big thing" trap**: Believing that completing one major task per day is insufficient, when for energy-aware systems, one major task is a significant achievement.
- **Energy denial**: Refusing to adjust plans when energy levels are lower than expected, leading to frustration and shame.

### Constructive Alternatives

- **Pacing over peaking**: Spread cognitive load across days rather than maxing out in one day.
- **Check-then-plan**: Always estimate energy before planning, not after.
- **Present-self respect**: Honor your current energy level rather than wishing for different levels.
- **Micro-accomplishments**: Value small completions highly; they add up over time without the cost of overreaching.

## Troubleshooting Energy Estimation

| If you consistently estimate ... | Try this adjustment |
|---|---|
| Higher than actual energy | Add 1-2 points to your estimate before planning |
| Lower than actual energy | Subtract 1 point if you've been overly cautious for 2+ weeks |
| Inconsistent across days | Track both estimated and actual energy for 2 weeks to find your calibration pattern |
| Unrelated to how I feel | Check if physical symptoms (pain, sleep, medication timing) are factored in |

## Next Steps: AI-Assisted Productivity

Now that you have energy-aware scheduling fundamentals, the next chapter covers setting up AI-assisted productivity tools that run locally and respect your energy and privacy. This includes configuring local LLMs, AI agents, and automation that work with your energy-aware task system.

**Quick start checklist:**
- [ ] Established your energy level estimation method (1-10 scale, physical symptoms, or teaspoon test)
- [ ] Added energy requirements to your tasks (1-10 scale)
- [ ] Implemented the energy-filtered daily planning routine
- [ ] Set up weekly review process for deferred tasks
- [ ] Noticed and recorded energy patterns over 2+ weeks
- [ ] Understood and avoided common energy-aware anti-patterns

