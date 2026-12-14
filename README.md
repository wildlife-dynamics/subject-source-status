# Subject Source Status Workflow

![Source deployment timeline: one lane per subject, current sources coloured Reporting, Late, Silent or Never reported (synthetic data)](resources/thumbnail.png)

*The deployment timeline, drawn from synthetic data (made-up subjects and sources).*

## Introduction

This workflow checks the tracking devices (sources) on a subject group's subjects. It shows which
are reporting, which have gone quiet and how long each has been deployed.

**What this workflow does:**
- Lists every source on the group's subjects now. Each row has the source's provider, model and ID,
  when it last reported, how long it has been deployed, its latest voltage and battery level, and a
  reporting status: Reporting, Late or Silent, as in the Subject Status workflow.
- Draws a deployment timeline. Each subject has a lane, with a bar for each source it has worn,
  coloured by the current source's reporting status.

Documentation: [https://wildlife-dynamics.github.io/subject-source-status/](https://wildlife-dynamics.github.io/subject-source-status/). For how it works step by step, see the [technical guide](https://wildlife-dynamics.github.io/subject-source-status/technical-guide.html).

## Prerequisites

1. **Ecoscope Desktop** installed on your computer.
2. **An EarthRanger data source** set up in Ecoscope, with an account that can see the subject
   group, its subjects' sources and their observations.
3. **A subject group** whose subjects have sources assigned in EarthRanger
   (Admin → Observations → Subject sources).

## Fill in the form

| Section | Field | What to enter | Default |
|---|---|---|---|
| Workflow Details | Workflow Name | A name for this run | required |
| Workflow Details | Workflow Description | A note about this run | empty |
| Connect to EarthRanger | Data Source | Your EarthRanger connection | required |
| Time Range | Since, Until | The period the current voltage and battery level are read from | required |
| Time Range | Timezone | Dates in the table and on the timeline are shown in this timezone | optional (UTC when empty) |
| Subject Group | Subject Group Name | The group to check, picked from the data source's groups | required |
| Subject Group | Include Inactive *(advanced)* | Also list subjects marked inactive in EarthRanger | on |
| Reporting Status | Turn amber when no report for more than | Time without a report before a source is **Late**. Use numbers with d, h or m, e.g. `1d`, `36h`, `1d 6h 30m` | `1d` |
| Reporting Status | Turn red when no report for more than | Time without a report before a source is **Silent**. Must be longer than amber | `3d` |

Set the amber and red times from the sources' fix interval. A collar that reports every hour is
late much sooner than one that reports twice a day.

## Run it

Press **Run**. The workflow reads only each source's latest fixes in the time range (one page of
50, and up to two more pages back when none of them has a voltage or battery reading), not every
fix, so a long time range doesn't make the run much slower.

## What the table shows

![The first columns of the Source Status table (synthetic data)](docs/assets/source-status-table.png)

| Column | Where it comes from |
|---|---|
| Status | **Reporting**: no longer than the amber time since the last report. **Late**: up to the red time. **Silent**: longer than the red time. **Never reported**: no report found. **No source**: the subject has no source on it now. The most urgent rows come first. |
| Subject | The subject's name |
| Source ID | The source's manufacturer ID (serial number) |
| Provider | The name of the source's provider in EarthRanger (e.g. Savannah Tracking, ER Track). For integrations this is often the integration's name (e.g. a Movebank study), because EarthRanger has no manufacturer field |
| Model | The source's model name. Empty when EarthRanger only holds the integration's name |
| Time Since Last Reported, Last Reported | The subject's last position, e.g. `2d 4h 10m`. When a subject has several sources on now, each source's last fix in the time range is used instead |
| Time Since Deployed, Deployed | The start of the source's assignment in EarthRanger. **Empty when no start date is set** |
| Current Voltage, Voltage Reading Time | The source's latest voltage reading in the time range, in volts |
| Battery (%), Battery Reading Time | The source's latest battery level in the time range (e.g. from ER Track phones) |

Durations are counted to the time the workflow runs, not to the end of the time range. Sorting a
time or date column sorts by the time itself, not its text.

**How the voltage is read.** The voltage comes from the observation details: the first of
`mainVoltage`, `batt`, `power`, `voltage` or `tag_voltage` that a reading has. Readings above 100
are taken as millivolts (e.g. Movebank's `tag_voltage`) and converted to volts.

**How the battery level is read.** The battery level comes from `battery` and is read by its size:

| Value | Read as |
|---|---|
| 0 to 1 | a charge level (0.55 is 55%) |
| above 1, up to 20 | volts (used as the voltage when the reading has none) |
| above 20, up to 100 | a percentage |
| above 100 | millivolts |

So a device that sends a whole-number percentage of 20 or less is shown as volts. Sources that send
none of these fields, or have no fix in the time range, have no voltage or battery level.

## The deployment timeline

![Source deployment timeline (synthetic data)](docs/assets/source-deployment-timeline.png)

- **Lanes and bars.** Each subject has a lane. Each bar runs from the assignment's start in
  EarthRanger to its end, or to now (the dashed line) when the source is still on. Current bars take
  the source's status colour; ended ones are grey.
- **Moving around.** **6M / 1Y / 2Y / All** set the range. Drag, or scroll sideways, to move
  through time; ctrl + scroll (pinch on a trackpad) zooms.
- **Details and search.** Hover a bar for its source, provider, deployment dates and last report.
  The search box filters subjects and sources.
- **Download CSV** saves the deployments shown (after a search, only the matches): subject,
  source, provider, model, deployed and ended dates, duration, whether it is on now, status and last
  report.
- **Undated assignments.** Assignments with no start date in EarthRanger can't be placed in time.
  They are listed under the lanes, under **deployments without a start date**. Set the start on
  each subject source in EarthRanger and they appear on the timeline.
- **Large groups.** The timeline is built for them: it stores its data compactly and draws only
  the lanes on screen, so a group with 10,000 deployments still opens and scrolls smoothly.

## Outputs

- **Dashboard**: the Source Status table and the Source Deployments timeline.
- `source_status.csv`: the table, with the minutes behind each duration.
- `source_status_table.html`: the table as a page.
- `source_deployment_timeline.html`: the timeline as a page.

## Documentation

- [Overview](https://wildlife-dynamics.github.io/subject-source-status/): the documentation site.
- [Technical guide](https://wildlife-dynamics.github.io/subject-source-status/technical-guide.html): steps, tasks, status and reading rules, outputs,
  and how to recompile and test.

The pictures in this README and the guide use synthetic data.
