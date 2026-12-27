[Masthan Puli](https://github.com/Pulimasthan25) / Personal projects

# PulseTrack

**A desktop time tracker built with Electron, TypeScript, Node.js and PostgreSQL**

[Explore Tech Vista](../tech-vista/README.md) · [LinkedIn](https://www.linkedin.com/in/masthanpuli/)

A laptop can stay open through a lunch break. If a time tracker only knows when a shift started and ended, that break looks like work. I built PulseTrack to record the shift, active time and idle periods separately.

## One shift, three kinds of data

| Record | Question it answers |
| --- | --- |
| Shift | When did the work session start and end? |
| Activity | How much active time accumulated during the shift? |
| Idle period | When did the user step away, and for how long? |

For example, a 09:00–10:00 shift with one 10-minute idle period spans **60 minutes**. If the rest of the shift was active, that gives **50 active minutes**. Keeping the idle interval makes the difference explainable.

## How the pieces fit

```mermaid
flowchart TD
    A["Electron desktop client"] -->|Shifts, activity and idle periods| B["Node.js and Express"]
    B --> C[("PostgreSQL")]
    B -->|Live configuration updates| D["Socket.IO"]
    D -->|User-specific events| A
    E["Angular dashboard"] -->|Request reports| B
```

**Recording time.** I separated shift updates from individual activity records. The client accumulates active time between updates, and the API stores it against the shift. An idle interval can be reviewed separately from the running total.

**Delivering live changes.** The client authenticates its Socket.IO connection with a JSON Web Token. I used separate rooms for user and administrator events, so a personal configuration change can reach the intended client without broadcasting it to everyone.

**Starting the services.** Docker Compose waits for PostgreSQL and MinIO health checks before starting the API. Persistent volumes keep stored data across container restarts. The desktop app runs on the user’s machine, separately from the server stack.

## Privacy and scope

The example above uses fictional times. Desktop activity data can be sensitive, so this walkthrough contains no real activity logs, screenshots or employee records.

*Personal project · Source code is private.*
