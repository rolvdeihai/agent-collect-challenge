PLAN.md

AgentCollect UX Bug Detection — Planning Document

Goal
Design a system that automatically detects UX issues from PostHog session replay traces before users report them.
The detector should not rely on page-specific rules or known bugs. Instead, it should recognize behavioral patterns that indicate a user expected something to happen, but the application failed to respond appropriately.
For every session, the detector should output:
•	flagged
•	severity
•	signals
•	reason
The primary design goal is generalization, not solving only the exaSmples provided.
________________________________________
Understanding the Problem
A UX bug is usually not a crash.
Instead, it is a breakdown between user expectation and system behavior.
Examples include:
•	Button appears clickable but does nothing
•	User repeatedly performs the same action
•	User abandons a task after interaction
•	Navigation unexpectedly fails
•	Validation loops
•	Silent failures with no feedback
These failures may not generate exceptions, so the detector cannot depend solely on JavaScript errors.
________________________________________
Questions I’d Ask First
1. What is the source of truth for expected behavior?
Why it matters
Replay events only show what happened.
They do not tell us what should have happened.
Default assumption
Product specifications, acceptance criteria, existing E2E tests, and engineering documentation represent expected behavior.
What changes
If a reliable behavioral specification exists, anomaly confidence can be increased whenever replay behavior contradicts expected product flow.
________________________________________
2. Which replay events are consistently available?
The README mentions:
•	$autocapture
•	$rageclick
•	$pageleave
while $exception may be missing.
Default assumption
I assume replay events contain sufficient interaction history but exceptions are unreliable.
What changes
If richer telemetry exists (DOM mutations, network failures, API responses), those become stronger confidence signals.
________________________________________
3. How many historical sessions exist?
Why it matters
This determines whether statistical learning or sequence learning is appropriate.
Default assumption
Initially there is limited labeled data.
What changes
As confirmed production examples accumulate, more advanced anomaly models can be introduced.
________________________________________
Detection Philosophy
Rather than detecting known bugs, detect unexpected behavioral states.
Instead of asking:
Did the Process button break?
Ask:
Did the user repeatedly attempt progress without receiving a meaningful system response?
This allows the detector to work on pages that have never existed before.
________________________________________
Architecture
PostHog Session Replay
          │
          ▼
Behavior Canonicalization
          │
          ├────────────────────┐
          ▼                    ▼
Behavior Features      Session Narrative
          │                    │
          ▼                    ▼
Behavior Classifier     Local Private LLM
          │                    │
          └──────────┬─────────┘
                     ▼
          Confidence Fusion
                     ▼
       Severity + Explanation
                     ▼
      Cluster Similar Sessions
                     ▼
         Engineering Dashboard
________________________________________
Stage 1 — Behavior Canonicalization
Raw replay events are converted into higher-level behavioral events.
Instead of reasoning about low-level telemetry like:
$rageclick
count = 4
the system produces canonical behavioral events:
•	User repeatedly interacted without feedback.
•	User abandoned task after interaction.
•	User encountered repeated validation attempts.
•	User refreshed repeatedly.
•	User navigated backwards after failed interaction.
This creates a stable representation independent of page names or UI implementation.
It also significantly reduces complexity for downstream models.
________________________________________
Stage 2 — Feature Engineering
Each session becomes a behavioral feature vector.
Interaction Features
•	Total interactions
•	Rage click count
•	Dead click count
•	Repeated identical action
•	Refresh count
•	Back/forward navigation
•	Validation retries
Timing Features
•	Session duration
•	Time before abandonment
•	Time between interactions
•	Idle duration
System Response Features
•	Navigation success
•	DOM changed
•	Loading indicator appeared
•	JavaScript exception
•	API failure
•	Button disabled
Behavioral Features
•	Interactions before state transition
•	Actions without response
•	Transition anomaly score
•	Task completed
•	Task abandoned
________________________________________
State Transition Model
Rather than memorizing complete replay sequences, I model transitions between behavioral states.
Example healthy flow:
Page Loaded

↓

User Interaction

↓

System Response

↓

Task Progress

↓

Task Completed
Possible failure:
User Interaction

↓

Repeated Interaction

↓

No Observable State Change

↓

Abandon Session
The detector focuses on whether expected state transitions occurred rather than specific buttons or pages.
This generalizes naturally to future features.
________________________________________
Classification
After feature extraction, each replay becomes a structured feature vector.
Initially I would use an interpretable classifier (Decision Tree or Gradient Boosted Trees/XGBoost).
Reasons:
•	Explainable predictions
•	Confidence scoring
•	Easy debugging
•	Performs well with structured features
•	Works with relatively small datasets
The classifier estimates the probability that a session represents a UX issue.
________________________________________
Local LLM Reasoning
The LLM is not responsible for deciding whether a bug exists.
Instead, it augments the detector.
Replay events are converted into compact behavioral narratives.
Example:
Client opened Imports.

Uploaded a CSV.

Clicked Process.

Application threw an unhandled exception.

Repeatedly clicked Process four more times.

Left the page without completing the workflow.
A small locally-hosted model can then:
•	summarize what likely happened
•	explain why the session appears abnormal
•	group semantically similar failures
•	generate engineer-friendly descriptions
Running locally avoids sending replay data containing debtor information to third-party services.
________________________________________
Confidence Fusion
No single signal should determine whether something is broken.
Instead, multiple independent signals contribute to the final confidence.
Example:
•	Transition anomaly
•	Repeated interaction
•	No state transition
•	Rage clicks
•	Session abandonment
↓
Combined confidence score
This reduces false positives while remaining interpretable.
________________________________________
Output
Example output:
{
  "session": "s-1004",
  "flagged": true,
  "severity": 0.91,
  "signals": [
    "Transition Anomaly",
    "Repeated Interaction",
    "Session Abandoned",
    "Unhandled Exception"
  ],
  "reason": "User repeatedly attempted to continue the workflow after the application stopped responding."
}
________________________________________
Privacy
Production replay data may contain debtor and payment information.
My design assumes:
•	replay data remains inside the company’s infrastructure
•	PII is masked before downstream analysis
•	raw replay data is never sent to third-party LLM APIs
•	retention policies limit stored replay data
•	only behavioral summaries leave the replay pipeline
________________________________________
Future Improvements
Once enough confirmed production examples exist, the detector can evolve beyond handcrafted behavioral features.
Possible additions include:
•	Hidden Markov Models for transition probability estimation
•	Sequence models (LSTM/Transformer) trained on behavioral state sequences
•	Automatic clustering of recurring UX issues
•	User-confirmed anomaly feedback to create high-quality labeled data
•	Continuous retraining using confirmed production incidents
I would intentionally begin with an explainable detector that engineers can trust, then introduce more sophisticated sequence models only after sufficient real-world data has been collected.
