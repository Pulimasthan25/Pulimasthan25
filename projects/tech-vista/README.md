[Masthan Puli](https://github.com/Pulimasthan25) / Personal projects

# Tech Vista

**A job board and applicant dashboard built with Angular, Express and PostgreSQL**

[Preview the public site](https://demo-techvista.vercel.app/) · [Explore PulseTrack](../pulsetrack/README.md)

A job posting is public. The resumes it attracts are private. I built Tech Vista to let a team publish openings, review applications and manage accounts without giving everyone the same level of access.

## From posting to review

| Who | What they can do | What I built |
| --- | --- | --- |
| Candidate | Find an opening and apply with a resume | An Angular careers page with text search, category filters and a file upload form |
| Hiring team | Review applications for a role | An Express API that associates application details with resume metadata in PostgreSQL |
| Administrator | Delegate work across a team | Separate permissions for posting jobs, reading applications and managing users |

```mermaid
flowchart LR
    A["Candidate"] --> B["Angular careers page"]
    C["Hiring team"] --> D["Admin dashboard"]
    B -->|Browse and apply| E["Express API"]
    D -->|Review with permission| E
    E --> F[("PostgreSQL")]
    E --> G["Resume storage"]
```

## Two design decisions

### Separate navigation from authorization

The Angular route guard directs signed-out visitors to the login page. The API checks permissions again for each protected operation. For example, the permission to publish a vacancy is independent of the permission to read a candidate’s application. A team can delegate those tasks to different people.

### Give users control over individual sessions

Suppose someone signs in on a shared computer and later realizes they left it open. I added login history, a list of active sessions and remote sign-out. From another device, the user can end the session on that computer while keeping the current one open. Idle timeouts cover sessions the user forgets about.

## Demo scope

The public preview shows the company site and careers interface. The free backend pauses when idle, so job listings are available only while the server is running. The admin dashboard requires sign-in. You can explore the site without submitting a real resume.

*Personal project · Source code is private.*
