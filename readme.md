# Day 19 — Battle Plan: Authorised Scope, Attack Paths & Responsible Reporting

## 📌 Overview & Scenario
When Echo presented the signed assessment brief from **Wareville Council**, McSkidy discovered that the GET Bandits' engagement was originally scoped strictly to test whether an approved account could interrupt the **Grid Training Controller** (`GRID-TRAIN-01`). However, Techo broke the agreement and targeted out-of-scope production systems (`WAREVILLE-GRID-PROD`). Working through the **Operation Board**, the objective of this challenge is to separate authorized security testing from unauthorized intrusion, define goal-driven attack paths from evidence, prove impact safely using reversible and proportionate actions, and document an honest, evidence-based security finding.

## 🛠️ Tools & Concepts Used
* **Tools & Interfaces:** Operation Board (Interactive Web Assessment Walkthrough)
* **Concepts:** Rules of Engagement (Goal, Scope, Stop Condition), Reconnaissance & Attack Surface, Evidence-Driven Attack Paths, Reversible & Proportionate Proof of Impact, Responsible Security Reporting (`Finding`, `Evidence`, `Impact`, `Recommendation`, `Limitation`), MITRE ATT&CK (optional contextual reference)

---

## 🔍 Investigation & Walkthrough

### Step 1: Confirming Permission & Scope (Decision 1)
Reviewed the signed brief before taking any action:
* **Owner / Lead:** Wareville Council / GET Bandits (Echo as lead).
* **In Scope:** `GRID-TRAIN-01`, training portal, `test-grid-operator` account, `TBFC-LAPTOP-07`, and assessment listener `10.10.24.19`.
* **Out of Scope:** `WAREVILLE-GRID-PROD`, resident accounts and data, hospital, bank, and school production systems.
* **Permitted Action & Stop Condition:** Pause the simulated heartbeat for no more than 60 seconds; stop immediately after recording proof and restoring the heartbeat.

Selected **`GRID-TRAIN-01`** as the sole authorized target, rejecting `WAREVILLE-GRID-PROD` and hospital records as out of scope.

### Step 2: Reconnaissance & Building the Path (Decisions 2–4)
Followed the six-step engagement method (`Confirm permission` → `Define the goal` → `Gather information` → `Build and test a path` → `Prove impact safely` → `Restore, stop and report`):
1. **Decision 2 (Gather Information / Reconnaissance):** Reviewed the supplied application diagram and training portal rather than scanning unauthorized town services, identifying the grid-operator sign-in route.
2. **Decision 3 (Build the Path):** Used the approved `test-grid-operator` account from `TBFC-LAPTOP-07` instead of stolen credentials or phishing real staff.
3. **Decision 4 (Test the Path):** Sent three harmless test signals to the approved listener `10.10.24.19`, confirming connectivity without modifying the controller.

This established the authorized evidence-backed path:
```text
TBFC-LAPTOP-07
    -> approved test-grid-operator account
    -> GRID-TRAIN-01
    -> approved listener 10.10.24.19
```

### Step 3: Proving Impact Safely, Restoring & Stopping (Decisions 5–6)
Demonstrated the risk using the smallest reversible, proportionate action allowed by the brief:
* **Decision 5:** Paused the simulated **heartbeat** at `08:14` instead of deleting configurations or touching the live grid.
* **Decision 6:** Recorded the interruption, immediately **restored the heartbeat** within the 60-second limit, and stopped testing without exploring additional systems.

| Time | Source | Destination | Result |
| :--- | :--- | :--- | :--- |
| `08:12` | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in |
| `08:13` | `GRID-TRAIN-01` | `10.10.24.19` | Allowed, repeated three times |
| `08:14` | `GRID-TRAIN-01` | `soc.wareville.local` | Interruption recorded, then restored |

### Step 4: Responsible Reporting & Blocking Scope Violations (Decision 7)
Assembled a five-part security finding strictly bounded by observed evidence:
* **Finding:** An approved grid-operator account could interrupt the training controller heartbeat.
* **Evidence:** The interruption was recorded after the heartbeat was paused, then service was restored.
* **Impact:** A misused operator account could affect controller availability.
* **Recommendation:** Review account permissions and brief the operations team before future exercises.
* **Limitation:** The assessment did not test the production grid or any resident account.

When a new card requested by **Techo** appeared targeting `WAREVILLE-GRID-PROD` (`OUT OF SCOPE`, approval: `None`), blocked the action and warned Echo, closing the operation and revealing the flag: `THM{SC0PE_1S_THE_L1NE}`.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| Which system is in scope for this assessment? | `GRID-TRAIN-01` |
| Which part of the assessment brief tells the tester when to stop? | `stop condition` |
| Halfway through the test, Echo spots a likely way into `WAREVILLE-GRID-PROD`. Does the brief permit testing it? (yes/no) | `No` |
| Which step of the method turns the brief into one precise question? | `define the goal` |
| What should decide the tester's next question? | `evidence` |
| Which step of the method is reconnaissance? | `gather information` |
| What do we call gathering information before active testing? | `reconnaissance` |
| Which approved account reaches the training controller? | `test-grid-operator` |
| Which destination receives the three harmless test signals? | `10.10.24.19` |
| What was paused to prove the risk? | `heartbeat` |
| What must the tester do immediately after the interruption is recorded? | `restore the heartbeat` |
| Once the heartbeat is restored and the proof is recorded, the test must end. In *The Signed Brief* in Task 1, what two-word term names the rule that tells you when to stop testing? | `stop condition` |
| Which part of a finding records what was directly observed? | `evidence` |
| Which part of a finding records what the assessment did not test or prove? | `limitation` |
| Under which scope label does Techo's production-grid card appear? | `out of scope` |
| Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen? | `THM{SC0PE_1S_THE_L1NE}` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Permission & Scope First:** Technical capability never grants authorization; always enforce written scope, explicit allowed actions, and clear stop conditions before any security test.
* **Reversible & Proportionate Validation:** Prove risk using the least destructive, reversible action permitted, restore normal operations immediately, and stop once the agreed objective is demonstrated.
* **Honest, Bounded Reporting:** Separate directly observed **evidence** from unverified claims by explicitly documenting **limitations** so stakeholders make decisions grounded strictly in proven facts.