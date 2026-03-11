[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

# Before we Begin
To ensure everyone is able to follow along, we'll be working from a [Gensler Worskpace](https://workspace.gensler.com/howtoavd.html).
Once you're in your Workspace of choice (for me, WEST Designer)

# Let's learn Python!
But first, a quick detour...
## Activity: Calendar analysis
Today, we're going to use the power of Python to analyze how much of our week we spend in meetings!

To do that, let's first export our calendar from Outlook...

### [Log into Outlook OWA](https://outlook.office365.com/)
### - Open settings by clicking the gear
![Outlook Settings Gear](asset/outlook_gear.png)
### - Navigate to Calendar -> Shared Calendars
![Outlook Calendar Settings](asset/outlook_calendar_settings.png)
### - Publish your calendar, and click on the *.ICS* link.
![Publish a Calendar](asset/outlook_calendar_publish.png)
![ICS Link](asset/outlook_ics_link.png)
### - Download the ICS file
![ICS In File Explorer](asset/downloaded_ics.png)

> Note: a lot of files are just text under the hood... try opening up your ICS file in Notepad or VS Code and take a look!

## Using Jupyter for Python
### Open Terminal of your choice
- WIN+R "cmd" to open command prompt
![Win+R cmd](asset/winr_cmd.png)
### Start up Jupyter Notebook
- `jupyter notebook` command
![Jupyter cmd](asset/jupyter_cmd.png)
### Open a new Notebook
![new notebook](asset/jupyter_new_notebook.png)
- Go ahead and "Select" the Python 3 (ipykernel) environment
- You can change the name of your notebook by clicking on the "Untitled" at the top


## Loading and inspecting the Calendar

### Install dependencies
First we run the following bit of code, and then we need to restart our Jupyter kernel.
To run this code, click the copy button here, then paste it into your notebook cell and press Shift + Enter (or click the play button)
```python
# The % is a "magic" command that lets you do more from your jupyter notebook
# In this case, we're invoking the "pip" CLI tool, which will help us install what we need
%pip install icalendar python-dateutil
```
You can restart the environment using this circular arrow icon at the top

![Restart Button](asset/jupyter_env_restart.png)

Re-running the cell, you should now see that all the requirements are satisfied for both of these packages

![packages installed](asset/icalendar_installed.png)


### Import Libraries

Importing is what actually makes the library available "here and now"
Note how sometimes we're importing specific things, and other times we are aliasing (nicknaming) the entire library into our "namespace"

```python
# The bread and butter packages of Python analytics
import pandas as pd # Dataframe manipulation
import matplotlib.pyplot as plt # Charts, plots, and graphs!

# Some tools we'll be using today
from icalendar import Calendar
from datetime import datetime, date, timedelta
from pathlib import Path
```

> Note: if in the future a package you're trying to import isn't found, you can probably install it via pip! Just do some basic Googling to make
> sure you've got the right name and that the package is well-trusted. The only difference between a useful library and a computer
> virus is the publisher's intent.

### Read the `.ics` file into memory

**Cell:**

```python
# Making a path will handle some of the nitty gritty for us
# # in particular, look how it "overloads" the division operator to handle file hierarchy!

ics_path = Path("Downloads") / "calendar.ics"

with open(ics_path) as f:
    cal_text = f.read()

print(cal_text[:300] + '...')
cal = Calendar.from_ical(cal_text)
```

### Transform each event to a dataframe row

-  In iCalendar, each meeting is typically a `VEVENT` component [\[icalendar.org\]](https://icalendar.org/iCalendar-RFC-5545/3-6-1-event-component.html), [\[icalendar....thedocs.io\]](https://icalendar.readthedocs.io/en/latest/_modules/icalendar/cal/event.html)
- Not every VEVENT is necessarily a “meeting”—could be reminders or all-day events—so we’ll handle both.

**Cell:**

```python
# We'll start with an empty List, a container whose first item is at events[0], second item at events[1], and so on
events = []

# Let's go through all the events in the calendar, one by one...
for component in cal.walk():
    # We only care about VEVENTS
    if component.name != "VEVENT":
        # continue means "go to the next component"
        continue

    summary = str(component.get("summary", ""))
    location = str(component.get("location", ""))
    dtstart = component.get("dtstart")
    dtend = component.get("dtend")
    transp = str(component.get("transp", ""))  # TRANSPARENT vs OPAQUE sometimes present

    # dtstart/dtend are vDDDTypes; .dt gives datetime or date
    start = dtstart.dt if dtstart else None
    end = dtend.dt if dtend else None

    # We're going to start by building each row as a Dictionary
    # In a dictionary, rather than [0], [1], [2], you specify where items live by putting a "key" before the colon.
    # for example, the summary lives at ["summary"]
    row = {
        "summary": summary,
        "location": location,
        "start": start,
        "end": end,
        "transp": transp
    }

    # Let's add the row to our events list to keep track of all of them as we go through this loop
    events.append(row)

# Now is when the magic happens. We built up our data so that we can automatically convert it to a pandas dataframe!
df = pd.DataFrame(events)
df.head()
```

### Clean up our Dataframe

Right now all our start and end dates are stored as "objects" -- we can see this using the "data types" method. This is because the all-day events are stored as dates, other events are stored as datetimes, and any event missing a start/end is gonig to have a `None`.

Let's get pandas to turn everything into a nice-looking UTC datetime

---
```python
# Let's flag all-day events (start is a date but not a datetime) so we can take a look

# instead of a for loop, looking at each row one-by-one, we can pass a set of instructions,
# here formatted as a "lambda function", to pandas, and it will take care of everything

df["is_all_day"] = df["start"].apply(lambda x: isinstance(x, date) and not isinstance(x, datetime))
```
---
```python
# Let's look at these...
df.loc[df["is_all_day"]].head()
# Try running this cell again after running the cell below it, and see the change!
# Think of each cell like its own little script

# Note:
# If you run a cell at the wrong time, it can mess things up!
# For example, running the cell above this one after having run the cell below this one will make "is_all_day" always false,
# since we converted everything to a datetime
```
---
```python
# Convert start/end to pandas datetime

df["start"] =pd.to_datetime(df["start"], utc=True, errors="coerce")
df["end"] = pd.to_datetime(df["end"], utc=True, errors="coerce")

# Duration in minutes (NaN if missing end)
df["duration_minutes"] = (df["end"] - df["start"]).dt.total_seconds() / 60
df[["summary","start","end","duration_minutes","is_all_day"]].head()
```

### Basic Sanity Check

```python
df["duration_minutes"].describe()
```

Possible issues:
- Negative durations? (timezone weirdness or bad data)
- Very large durations? (all-day events or multi-day holds)
- Missing end times? (rare, but possible)

***

# Let's Analyze!

### Filter to one work week

### Pick a week window

```python
# Keep only timed events for meeting analysis (optional; discuss why)
df_week = df[~df["is_all_day"]].copy()

# Try things without this filter, then with it
# You could also try filtering based on the summary

# df_week = df_week[df_week["transp"].str.lower() != "transparent"]

# Determine a "week of interest" from the earliest event in the export
week_start = pd.to_datetime('2026-02-23',utc=True)
week_end = week_start + pd.Timedelta(days=7)

df_week = df_week[(df_week["start"] >= week_start) & (df_week["start"] < week_end)].copy()

# Weekdays only (Mon–Fri)
df_week = df_week[df_week["start"].dt.weekday < 5]

df_week.head(10)
```

## How much of the week is meetings?

```python
total_minutes = df_week["duration_minutes"].sum()
total_hours = total_minutes / 60
print(f'{total_hours=}')
pct_of_week = (total_hours / 40)
print(f'{pct_of_week=:.2%}')
```

### Daily time

```python
daily_minutes = df_week.groupby(df_week["start"].dt.date)["duration_minutes"].sum()
daily_hours = daily_minutes / 60
daily_hours
```

## Visualize it

### Bar chart: hours in meetings per day

```python
daily_hours.plot(kind="bar")
plt.ylabel("Hours in meetings")
plt.title("Meeting Time per Day (from .ics)")
plt.tight_layout()
plt.show()
```
