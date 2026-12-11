# Schedule

The team built this Gantt chart in September 2024. It is redrawn below in Mermaid so it renders on GitHub; dates are read from the original chart and may be off by a day.

```mermaid
gantt
    title ImHungry.org project timeline (Fall 2024)
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Initiating
    Project charter approval      :done, i1, 2024-10-02, 2d
    Stakeholder meeting           :done, i2, 2024-10-03, 3d
    Project kickoff meeting       :milestone, i3, 2024-10-06, 1d
    section Planning
    Define scope                  :p1, 2024-10-07, 2d
    Create WBS                    :p2, 2024-10-10, 4d
    Develop schedule              :p3, 2024-10-15, 2d
    Conduct risk assessment       :p4, 2024-10-19, 3d
    Budget planning               :p5, 2024-10-22, 2d
    Project plan approval         :p6, 2024-10-26, 2d
    section Executing
    Resource allocation           :e1, 2024-10-29, 2d
    Project team training         :e2, 2024-10-31, 4d
    Project execution             :e3, 2024-11-03, 18d
    section Monitoring & Controlling
    Performance reporting         :m1, 2024-10-29, 40d
    Quality control               :m2, 2024-10-31, 41d
    Risk management               :m3, 2024-11-01, 42d
    section Closing
    Final project review          :c1, 2024-12-01, 2d
    Handover to client            :c2, 2024-12-07, 3d
    Project documentation         :c3, 2024-12-09, 4d
    Lessons learned               :c4, 2024-12-15, 2d
    Project closure approval      :milestone, c5, 2024-12-20, 1d
```

Original image: [gantt-original.jpg](../../assets/gantt-original.jpg)

## Notes
- Monitoring and controlling runs in parallel with execution, as PMBOK intends, rather than as a phase after it.
- This course schedule compresses the lifecycle to fit the semester (closure Dec 20, 2024). The charter baseline ran to January 21, 2025. See [milestones](milestones.md) for how the dates moved.
