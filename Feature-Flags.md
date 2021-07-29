Sources:
- [Intentional Deployment: Best Practices for Feature Flag Management](https://www.youtube.com/watch?v=AD8LSdy7b2s)
- [Feature Toggles: The Good, The Bad, and The Ugly with Andy Davies](https://www.youtube.com/watch?v=r7VI5x2XKXw)

Story: Knight Capital Group held $365m at 9:30am, and lost $460m by 10:15am because a new feature was using an old/existing feature flag unbeknownst to the team.

How this could've been prevented.

## For Every Flag

- Name toggles well

### Visibility

Be able to know about this at anytime
- State - is it on/off?
- History - more specific to each project, but for every flag:
  - When did it last change?
  - Why did it change?
  - Who changed it?
  - What's the history of the flag?
    - on/off?
    - Rollout percentage?
    - Target audience?
- Metrics - for every flag:
  - Is it being used?
    - How many times has it been evaluated?
    - When was the last time it was evaluated?
  - What metrics are tracking its success/failure?
- Expiration - for every flag:
  - When does this flag need to be removed?
  - Who's responsible for taking it out?
  - Lifespan? Hours, Days, Weeks?
  - Lifespan depends on how long the system takes to get meaningful results
  - Removing the flag is part of the dev life cycle.
- Implementation
  - Reduce the number of instances
  - Move up to increase visibility...or move down to decrease visibility...

### Collaboration

What needs to be gated behind this flag?
- Docs?
- Marketing Material?

Who's controlling the flag?
- Developer, release team, PM, etc.

Who needs to be notified of this change?

Accountability
- Tracked in a shared place
- Alerting set up on your monitoring/metrics

## For Flags in System

- Who owns managing features as a whole?
  - Release team? PM? Engineering manager?
- How many flags are in the codebase?
- What are they in the code?
- What percentage flags are rolled out to X%?
- Which flags are expired/expiring in X days?
- WIP Limit, i.e. maybe 2 WIP FFs allowed because they're big features.

## Types of Flags

Where the toggles are defined. From least to most flexible.
1. Compile-time 
  - e.g. SQL Profiler should only be in dev env
  - e.g. Different printer/scanner firmware
2. Startup (e.g. Microservices)
  - Implementation: Dependency Injection. Have Interface, and startup script loads concrete class based on flags.

3. Run-time 
  - e.g. "Buy It Now" button gets data in the background first
  - e.g. User-specific flag (maybe to allow buggy user to beta test)
  - Implementation: Factory "Router" class that takes in flags, and concrete implementations of the interface. 