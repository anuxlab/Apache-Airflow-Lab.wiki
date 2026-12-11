# Sensors and Deferrable Operators

> **Level:** intermediate → advanced. Waiting efficiently: how not to burn worker slots on tasks that do nothing.

## 1. The waiting problem
Many tasks wait for something external: a file, a partition, an API job, another DAG. If the waiting task occupies a **worker slot**, slots drain while no real work happens.

## 2. Three ways to wait
| Mode | Mechanism | Slot usage while waiting | Latency to notice event |
|---|---|---|---|
| **poke** (sensor) | task loops and sleeps inside the worker | **held for the whole wait** | ≤ poke interval |
| **reschedule** (sensor) | task checks, then exits and is rescheduled | only during each check | ≤ reschedule interval |
| **deferrable** operator | task *defers* to a **trigger** running as an asyncio coroutine in the **triggerer**, freeing the slot | **none** (a coroutine in triggerer) | ~immediate on event |

![Sensor modes](images/fig-sensor-modes.png)
<sub>Figure 1 — Worker-slot occupancy during a 60-minute wait with a 60-second poke interval and 2-second checks.</sub>

```mermaid
sequenceDiagram
  participant W as Worker slot
  participant T as Triggerer
  participant X as External system
  W->>T: defer(trigger) — slot released
  loop async wait (thousands of triggers per process)
    T->>X: poll / subscribe
  end
  X-->>T: event
  T->>W: resume task on a worker
```

## 3. Deferrable operators in practice
Many provider operators have `deferrable=True` options (e.g. waiting for a cloud job). Custom triggers implement an async `run()` generator yielding a `TriggerEvent`. The **triggerer** is an extra component to deploy and monitor; triggers must be non-blocking.

## 4. Numericals
**N1 — slot cost.** One sensor waits 60 min. Poke mode vs reschedule (60 checks × 2 s each) vs deferrable.

<details><summary><b>Solution</b></summary>

**Step 1 — poke mode**
- slot held for the whole wait: 60 min × 60 s = **3,600 slot-seconds**

**Step 2 — reschedule mode**
- 60 checks × 2 s each = **120 slot-seconds**

**Step 3 — deferrable mode**
- a coroutine in the triggerer → **≈ 0 worker slot-seconds**

**Step 4 — compare**
- Reschedule uses 3,600 / 120 = **30× less** than poke.
</details>

**N2 — starvation.** A pool has 16 slots. 24 sensors in poke mode (1 slot each) wait for files that arrive in 2 hours. Real work tasks needing slots from the same pool: what happens?

<details><summary><b>Solution</b></summary>

**Step 1 — slots taken by sensors**
- min(24 sensors, 16 slots) = 16 sensors run
- 24 − 16 = 8 sensors wait in the queue

**Step 2 — slots left for real work**
- 16 − 16 = **0**

**Step 3 — consequence**
- Real tasks cannot run until sensors finish (about 2 hours): starvation.

**Fixes**
- reschedule or deferrable mode
- a separate pool for sensors
- sensor timeouts
</details>

**N3 — event latency.** Poke interval 5 min; the file arrives uniformly at random between checks. Expected detection delay?

<details><summary><b>Solution</b></summary>

**Step 1 — model**
- The file arrives at a uniformly random time between two checks (interval 5 min).

**Step 2 — expected delay**
- mean = 5 / 2 = **2.5 min**
- worst case = **5 min** (plus start-up)

**Step 3 — with a deferrable trigger polling every 10 s**
- mean = 10 / 2 = **≈ 5 s**
</details>

## 5. Choosing
```mermaid
flowchart TD
  W{"Waiting for an external condition?"}
  W -->|"short wait under 1 min"| P["poke is fine"]
  W -->|"long wait, provider offers deferrable"| D["deferrable operator"]
  W -->|"long wait, no deferrable option"| R["sensor in reschedule mode + timeout"]
  D --> M["monitor the triggerer"]
  R --> M2["dedicated pool for sensors"]
```
**Always set a `timeout`** and a sane `poke_interval`; prefer **asset-driven scheduling** when the "condition" is "upstream data was produced" ([Scheduling](Scheduling-and-Time-Semantics)).

## Questions and answers

<details><summary><b>[Basic]</b> Why are poke-mode sensors expensive?</summary>

They hold a worker slot for the entire wait.
</details>
<details><summary><b>[Basic]</b> What is the triggerer?</summary>

A component that runs many deferred tasks' triggers as async coroutines so no worker slot is held.
</details>
<details><summary><b>[Intermediate]</b> Reschedule vs deferrable — when pick reschedule?</summary>

When no deferrable operator exists or you do not want to run a triggerer; it frees the slot between checks at the cost of scheduling overhead per check.
</details>
<details><summary><b>[Intermediate]</b> Which E10 result matters for reschedule sensors?</summary>

Each reschedule incurs scheduler/executor latency (gap ≈ 0.18 s + 0.65 × idle-sleep); a short poke interval multiplies that overhead.
</details>
<details><summary><b>[Advanced]</b> What makes a custom trigger unsafe?</summary>

Blocking calls inside the async loop (they stall every trigger in that triggerer process); use async libraries or run blocking work in an executor thread.
</details>
<details><summary><b>[Advanced]</b> How do you size a triggerer?</summary>

Estimate concurrent triggers, their polling frequency and I/O cost; measure event-loop lag and CPU; scale triggerers horizontally and cap triggers per process (capacity setting).
</details>

## References
- Deferring tasks — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/deferring.html>
- Sensors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/sensors.html>
