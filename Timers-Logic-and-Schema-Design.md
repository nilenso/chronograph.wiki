
# Table of Contents

1.  [Story: As a user, I want to track time against a task](#org96368f1)
    1.  [Design 1: Model time tracking in terms of Timers and TimeSpans](#org445af2e)
    2.  [Design 2: Model time tracking in terms of Sessions](#org7159871)
    3.  [Future Work](#org9abc04d)


<a id="org96368f1"></a>

# Story: As a user, I want to track time against a task

<https://www.pivotaltracker.com/story/show/174921374>
We design this ignoring conflict resolution arising from offline / multi-client scenarios.  The conflict resolution method is deemed future work.

Two designs are presented. We chose to go with "Design 1", because it appears to be more general than "Design 2".


<a id="org445af2e"></a>

## Design 1: Model time tracking in terms of Timers and TimeSpans

We assume our members prefer to clock time against tasks, the way they do in Harvest.

Thus, a Chronograph "Timer" works like the Harvest timer:

-   A team Member is expected to clock time against a Task.
-   A Task is some pre-defined type of work that the admin has configured.
-   A Member creates a Timer to clock their time against a Task, and optionally adds a descriptive note to the Timer.
-   A Member may start/stop the timer multiple times in a day, and perhaps also over multiple days. Each start/stop interval is a TimeSpan.
-   The grand total duration of the Timer is simply the sum of the duration of each TimeSpan.
-   However, a Timer may be reported in other ways, on a member's TimeSheet.
    -   If a TimeSheet is rendered as a "daily view", then the same Timer could appear on multiple days, but each row would sum the Timer duration for the day in question.
    -   Likewise, if a TimeSheet is rendered as a "monthly rollup" view, then a Timer would appear once for the month, and Timer duration would be the total of all TimeSpans falling in the month.

Timer data would <span class="underline">conceptually</span> look like this:

    {:timer-id 42 ;; globally unique id
     :user-id 24  ;; the user who created the timer
     :task {:id 1 :name "Coding"} ;; points to the task defined by the admin
     :note "Code chronograph 'track time' logic" ;; some free text entered by the member who created the timer
     :timer-created 1600600000 ;; the time the timer record was created in the db
     :timer-updated 1600700000 ;; the time the timer record was updated in the db
     :time-spans [;; suppose this timer represents a multi-day activity
                  ;; day 1 - let's say we started work this day
                  {:start 1600780998 :stop 1600712345}
                  {:start 1600780998 :stop 1600712345}
                  {:start 1600780998 :stop 1600712345}
                  ;; day 2 - say we did 2 more sessions
                  {:start 1600780998 :stop 1600712345}
                  {:start 1600780998 :stop 1600712345}
                  ;; day 3 - let's say we finally finished in this one session
                  {:start 1600780998 :stop 1600712345}]}

The abstract representation would translate into two SQL tables:

-   Timers table
    -   ID (UUID, primary key)
    -   User ID (foreign key)
    -   Task ID (foreign key)
    -   Note (free text)
    -   Created (utc, server time)
    -   Updated (utc, server time)
-   TimeSpans table
    -   ID (UUID, primary key)
    -   Timer ID (foreign key)
    -   Start (utc, server time)
    -   Stop (utc, server time)
    -   Created (utc, server time) &#x2013; will be same as start for the online-only design
    -   Updated (utc, server time) &#x2013; will be same as start for the online-only design


<a id="org7159871"></a>

## Design 2: Model time tracking in terms of Sessions

We think in terms of individual Sessions, which we can roll up into aggregates.

A Session records start/end time for a Task.

-   When a Team member starts a Session, they select the Task and optionally a note.
-   A team member may back-fill Sessions by manually entering start/end times.
-   Session data is aggregated by Task IDs and time period:
    -   Time spent is a reported as a sum of intervals in a given aggregate
    -   Notes are compiled as a list of available notes, in the given aggregate

A Session based model may need just one table:

-   Sessions table
    -   ID (UUID, primary key)
    -   User ID (foreign key)
    -   Task ID (foreign key)
    -   Note (free text, optional)
    -   Start (utc, server time) &#x2013; assumes online-only interaction
    -   Stop (utc, server time) &#x2013; assumes online-only interaction


<a id="org9abc04d"></a>

## Future Work

Dealing with user error and conflicting TimeSpans.

Factors that introduce user error:

-   What a task is, semantically.
    -   org -> client -> task
    -   Not related to the model, but a factor for mistakes
    -   Coding
    -   Phone call
    -   IPM
    -   Daily Standup
    -   Administrative

-   Start time
    -   Forget to start
    -   start-timer API call fails (same as offline)
    -   Wrong start time

-   End time
    -   Forget to end
    -   end-timer API call fails
    -   Wrong end time

-   Multiple device (web, mobile, desktop) times
    -   Start from A
    -   End from B
    -   Record both on server

-   Interleaved actions
    -   Start on A
    -   End on B
    -   End on A

-   Need for "override" semantics
    -   One api to add fresh entries
    -   A separate api to make correcting entries? Or an "override" flag?