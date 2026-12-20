[Bhavya Gupta](../README.md) / [Project directory](../PROJECTS.md)

# Why DayPilot counts attempts and leaves the code in your browser

Suppose you spend 25 minutes trying one solution to *Two Sum* and another 12 writing a faster one. Tomorrow, you want to know two things.

- **How much practice did I get?** DayPilot can show two attempts and 37 minutes.
- **Why was the second attempt faster?** Open DSA Intelligencia to compare the two solutions and read your notes.

That distinction shaped the design. I wanted a single dashboard for four trackers, but only the tracker needs the full record of each attempt.

![Four trackers share progress totals with DayPilot when connected.](../assets/daypilot.svg)

## Start with the question the dashboard needs to answer

Each tracker counts progress a little differently. The [JavaScript connector](https://github.com/PRITHVIBO/daypilot-main/blob/main/assets/tracker-connector.js) reads the local data and builds a new summary from a short list of fields.

- **DSA Intelligencia** counts journal entries and adds up the minutes in them.
- **QueryQuest** uses the attempt count saved on each SQL question. It has no time log, so a zero in the minutes field means no time was recorded.
- **StackForge** leaves archived and deleted web projects out of the active total.
- **CloudLab** counts projects in the learner’s plan. Browsing a catalogue of hundreds of examples shouldn’t add hundreds of unfinished projects to the dashboard.

## Follow one practice session

Run this example from the root of the [DayPilot repository](https://github.com/PRITHVIBO/daypilot-main) in Bash with Node.js 22 or later. It uses sample data and runs entirely on your machine.

```sh
node <<'JS'
const { summarize } = require('./assets/tracker-connector.js')
const session = {
  questions: [{
    id: 'two-sum',
    status: 'Solved',
    bruteForceSolution: 'Check every pair',
    optimizedSolution: 'Look up the complement in a map'
  }],
  attemptsByQuestion: {
    'two-sum': [
      { minutes: 25, notes: 'Repeated work in the inner loop' },
      { minutes: 12, notes: 'Look up the complement before inserting' }
    ]
  },
  reviews_due: 0
}
console.log(JSON.stringify(summarize('dsa', session), null, 2))
JS
```

The result distinguishes one solved problem from two attempts.

```json
{
  "source": "dsa",
  "total": 1,
  "completed": 1,
  "in_progress": 0,
  "attempts": 2,
  "minutes": 37,
  "reviews_due": 0
}
```

There’s no problem ID, solution or note in that object. Adding another private field to the journal won’t put it in the summary. The connector would have to select it explicitly.

## Keep the dashboard honest

When a learner opts in, the connector adds a capture time and sends the summary. The [PHP endpoint](https://github.com/PRITHVIBO/daypilot-main/blob/main/tracker_ingest.php) checks the token, tracker and website origin. It rejects older summaries so a delayed upload can’t overwrite newer progress.

The [storage code](https://github.com/PRITHVIBO/daypilot-main/blob/main/connections.php) keeps one snapshot per account, tracker and day. If the browser sends the same two attempts twice, the dashboard still shows two attempts. Adding incoming totals together would count the same work twice.

The trade-off matters when you change devices. **A progress summary can’t restore your solutions.** Export a backup from the tracker before you change browsers or clear local storage.

## Check it yourself

Run the [four summary tests](https://github.com/PRITHVIBO/daypilot-main/blob/main/tests/tracker-summary.test.js) from the repository root. They check the totals, including the fields that should stay out of the result.

```sh
node --test tests/tracker-summary.test.js
```

[Connect a tracker](https://github.com/PRITHVIBO/daypilot-main/blob/main/CONNECTED-DASHBOARD.md#connect-the-existing-trackers) · [Read the API tests](https://github.com/PRITHVIBO/daypilot-main/blob/main/tests/connections-http.py) · [Back to the profile](../README.md)
