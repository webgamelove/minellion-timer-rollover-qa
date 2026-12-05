# Minellion.net timer and UTC rollover checks

A timed browser quiz has two clocks to check. The round deadline determines if a guess arrived on time. The UTC day determines which Daily challenge a saved run belongs to. This small example models both independently, using one synthetic round and no question bank.

## Run the checks

Save the block as `timer-checks.mjs` and run `node timer-checks.mjs`. The script uses Node.js built-ins.

```js
import assert from 'node:assert/strict';

const utcDay = ms => new Date(ms).toISOString().slice(0, 10);
const start = ms => ({ day: utcDay(ms), deadline: ms + 20_000, outcome: null });

function restoreDaily(raw, now) {
  const saved = JSON.parse(raw);
  return saved.day === utcDay(now) ? saved : null;
}

function settle(round, now, action) {
  if (round.outcome !== null) return null;

  if (now >= round.deadline) {
    round.outcome = 'timeout';
  } else if (action === 'accept') {
    round.outcome = 'correct';
  } else if (action === 'pass') {
    round.outcome = 'skipped';
  } else if (action === 'reject') {
    return 'invalid';
  }

  return round.outcome;
}

const midnight = Date.parse('2026-11-21T00:00:00.000Z');
const beforeMidnight = midnight - 30_000;
const before = start(beforeMidnight);
assert.equal(settle(before, before.deadline - 1, 'accept'), 'correct');

const atDeadline = start(beforeMidnight);
assert.equal(settle(atDeadline, atDeadline.deadline, 'accept'), 'timeout');

const retry = start(beforeMidnight);
const originalDeadline = retry.deadline;
assert.equal(settle(retry, beforeMidnight + 1_000, 'reject'), 'invalid');
assert.equal(retry.deadline, originalDeadline);
assert.equal(retry.outcome, null);
assert.equal(settle(retry, originalDeadline - 1, 'accept'), 'correct');

const passed = start(beforeMidnight);
assert.equal(settle(passed, beforeMidnight + 1_000, 'pass'), 'skipped');
assert.equal(settle(passed, passed.deadline, 'tick'), null);
assert.equal(passed.outcome, 'skipped');

const saved = JSON.stringify(start(beforeMidnight));
const reloaded = restoreDaily(saved, midnight - 15_000);
assert.equal(reloaded.deadline, originalDeadline);
assert.equal(settle(reloaded, originalDeadline - 1, 'tick'), null);
assert.equal(settle(reloaded, originalDeadline, 'tick'), 'timeout');
assert.equal(restoreDaily(saved, midnight), null);
assert.equal(utcDay(Date.parse('2026-11-21T08:00:00+08:00')), '2026-11-21');

console.log('Timer and UTC rollover checks passed.');
```

## Compare with browser behavior

In [Minellion.net](https://minellion.net/), try opening solo Practice, entering an obviously invalid answer and refreshing before the round ends. The remaining time should continue from the original deadline. After pressing Pass, the old timer should leave the recorded outcome alone. For Daily, an already running round can finish when UTC midnight arrives. Reopening Daily or advancing to the next round loads the new UTC challenge.

The example focuses on clock and state transitions. The game applies additional checks for the saved seven-question board and accepted answers. Its production engine tests also cover round selection, invalid guesses and timeouts. [Player manual](https://minellion.net/manual/)
