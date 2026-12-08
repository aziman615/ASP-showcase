# ASP — Project Planning & Reporting

**A local web application for planning work, tracking progress, and presenting clear project updates.**

Project owner and developer: **[Aziman · @aziman615](https://github.com/aziman615)**

**React · JavaScript · Node.js · Express · MySQL · Vite**

![ASP overview showing three fictional projects, task totals, and progress summaries](assets/01-overview.png)

## Why I built ASP

Keeping task lists, schedules, progress updates, and weekly reports in separate places makes project reporting harder than it needs to be. ASP brings those activities into one local workspace, so the same saved task information can support daily planning and management updates.

My work on ASP covers the project and task workflows, interactive timelines, planned-versus-actual comparisons, presentation views, weekly reporting, and the system-design editor. I refined the interface around practical reporting needs: readable progress percentages, clear date ranges, visible delays, compact task rows, and presentation-friendly layouts.

## Feature tour

**[Watch or download the 20-second demo walkthrough (MP4)](assets/asp-feature-tour.mp4)**

The walkthrough shows six screens from the application. All projects, team members other than the developer, tasks, and workflow examples shown here are fictional demonstration data.

| Feature | What it supports |
| --- | --- |
| Project overview | Review project progress, completed work, open tasks, and target dates. |
| Interactive Gantt timeline | Organize task groups, assign owners, reschedule work, and visualize dependencies. |
| Planned vs actual | Compare original dates with recorded work, show saved completion percentages, and distinguish additional work and time beyond plan. |
| Task board and quick updates | Review task status, update several tasks together, and track completion through checklists. |
| Presentation mode | Present project roadmaps, expand groups, review task details, and print or export presentation pages to PDF. |
| Weekly reports | Generate editable updates from tasks, save weekly snapshots, download Word documents, and print to PDF. |
| System design and flowcharts | Draw components and standard flowchart shapes, connect and label arrows, and export SVG, Mermaid, JSON, or a design document. |
| Local persistence and files | Store workspace records in MySQL, retain task attachments locally, and preview supported file types. |

## Screenshots

### Interactive timeline

Tasks and groups share a calendar with separate planned, recorded actual, and additional-plan lanes. Percentages show saved task completion; striped extensions identify recorded work beyond the plan.

![ASP timeline with task groups, owner initials, completion percentages, dependency arrows, and late-work indicators](assets/02-timeline.png)

<details>
<summary><strong>Task board — review the work by status</strong></summary>

Tasks can also be reviewed in a board organized by their current status.

![ASP task board with fictional tasks organized by status](assets/03-task-board.png)

</details>

<details>
<summary><strong>Presentation mode — explain progress clearly</strong></summary>

A dedicated presentation view brings project status, progress, planned dates, recorded work, and additional scope into one roadmap.

![ASP project roadmap in presentation mode with separate planned and actual bars](assets/04-presentation.png)

</details>

<details>
<summary><strong>Weekly report — reuse saved project updates</strong></summary>

The report groups each project's summary and next actions into an editable weekly document, with consistent status highlighting and Word/PDF export options.

![ASP weekly report using fictional project summaries and action dates](assets/05-weekly-report.png)

</details>

<details>
<summary><strong>Flowchart editor — map a process visually</strong></summary>

Standard shapes, editable connections, Yes/No branches, a properties panel, and export controls support early system planning.

![ASP flowchart editor showing a fictional request-review process with Yes and No branches](assets/06-flowchart.png)

</details>

## Technical approach

```mermaid
flowchart LR
    UI[React interface] --> API[Local Node.js / Express API]
    API --> DB[(MySQL workspace)]
    API --> Files[Local attachment storage]
    API --> Reports[Word report generation]
```

- **Frontend:** React and JavaScript, built with Vite; SVG-based timelines and diagrams.
- **Backend:** Node.js and Express, with request validation and serialized workspace updates.
- **Persistence:** MySQL for project records, report snapshots, and saved diagrams; local file storage for attachments. A separate demo mode supports sample workspaces.
- **Data handling:** Planned dates and recorded actual dates remain separate. Checklist completion drives progress, and saved diagram revisions protect against conflicting edits.
- **Quality checks:** Automated checks cover API behavior, scheduling, validation, reporting, persistence, and diagram workflows; browser checks exercise key user journeys.

ASP is designed for a trusted local workspace. Its application source is maintained in a private repository. This public showcase presents the interface, feature scope, and demo assets.

## Developer

**Aziman** — [GitHub profile](https://github.com/aziman615)

Explore my GitHub profile for more projects.
