# Policy: Public Service Standups

**Scope**: Daily operations of public offices.

## Requirements
- **MUST** hold a 15-minute "Public Standup" at 8:00 AM daily (Live streamed).
- **SHOULD** answer: What did we build yesterday? What are we building today? Any blockers (Corruption/Red tape)?
- **MAY** allow citizens to ask questions via an interactive "Chatbot."

## Typical Standup Log
> **County Clerk**: "Yesterday we processed 50 business permits. Blocker: The server at the Treasury was down for 2 hours. Today we're aiming for 70."

## Failure Modes
- **Stale Updates**: Giving the same update for 3 weeks (The 'In Progress' trap).
- **Avoiding Blockers**: Pretending everything is fine while the system is crashing.

## Metrics
- `Velocity`: Permits processed per day.
- `Bugs Fixed`: Issues resolved from citizen reports.
