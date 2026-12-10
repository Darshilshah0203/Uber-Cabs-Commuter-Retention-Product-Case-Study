# Uber Cabs: Winning Back Daily Commuters

A product sense case study on how Uber could improve retention among daily commuters by reducing the impact of last-minute driver cancellations.

> Independent case study. Not affiliated with Uber. The solution and metrics are proposals and have not been built, tested or validated with user research yet.

📄 **[View the full deck](./Uber_Cabs_Case_Study.pdf)**

---

## Problem

Using the product as a rider surfaced two trust-breaking problems:

1. **Last-minute cancellation:** a driver is assigned, then cancels.
2. **Fare mismatch:** the ride is booked at ₹450 and charged ₹480.

**Goal:** improve retention among daily commuters, for whom reliable pickup and predictable price matter most.

This case designs a solution for cancellations first. Fare mismatch is the next step.

## Approach

`Observe → Understand users → Frame the problem → Plan research → Brainstorm → Prioritise → Design flows`

## Jobs To Be Done

| Job | Statement | Today's workaround |
|---|---|---|
| Reliability | When I book a ride, I want confidence the driver will arrive, so I reach on time without stress. | Rebook, or switch to Ola/Rapido |
| Price clarity | When I book a ride, I want to know what I will pay, so I can plan and avoid surprises. | Compare apps, or switch |

## Research Plan (not yet run)

| Hypothesis | Method | Success signal |
|---|---|---|
| The fare mismatch, not just a high price, erodes trust | Interview 10-12 commuters | 60%+ say the surprise pushed them to a competitor |
| Riders switch apps after a cancellation and don't return | Interview 10 commuters with a recent cancellation | 65%+ opened a competitor and none recall Uber offering recovery |

## Ideation and Prioritisation

I generated 19 ideas across transparency, driver behaviour, matching and prediction, and recovery. I shortlisted 13 and scored them with RICE on a 1-3 scale:

`RICE = (Reach × Impact × Confidence) / Effort`

The top five were completion incentives, streak rewards, real-time risk detection, rider credits and auto-reassignment.

## Solution: Prevent, Detect, Recover

```mermaid
flowchart LR
    A["Prevent<br/>Completion incentives<br/>Streak rewards"] --> B["Detect<br/>Real-time cancellation risk:<br/>driver stationary or moving away"]
    B --> C["Recover<br/>Auto-reassignment<br/>Rider compensation credits"]
```

- **Rider:** after a cancellation, a new driver is searched for automatically, with no rebooking. Credit applies only past a delay threshold.
- **Driver:** rewards are tied to completing rides, not just accepting them.

## Success Metrics (proposed)

**North star:** % of daily commuters who book again within 7 days

| Type | Metrics |
|---|---|
| Supporting | Driver cancellation rate (driver cancellations / accepted rides), ride completion rate, time to reassign, post-cancellation app return |
| Guardrails | Incentive and credit cost per completed ride, driver acceptance rate, credit misuse |

## Next Steps

1. Run the interviews and update confidence scores.
2. Pilot auto-reassignment and credits in one city zone with a control group.
3. Tackle fare mismatch with a live fare breakdown and change alerts.

---

**Author:** Darshil
