# Four hangs our script counted as catches

```
CASE     2026-12
JOB      Software, with code review: a publish script
CLIENT   [removed]
SCOPE    A small static site, and the shell script that publishes
         it to a web server
ACCESS   The code and its tests on a development machine. Root
         on the web server through the script, for a rehearsal,
         the publish and a clean-up.
REMOVED  Names, hostnames, paths
```

The job was small. The script does its writing as root on the far side, so it got the full treatment.

## Planting faults

Passing tests tell you the code does what the tests check. They do not tell you whether the tests would notice if it stopped.

So we break the code on purpose, one small change at a time, and run the tests against each broken copy. Each broken copy is a mutant. A mutant the tests fail on is caught. A mutant they pass on is a hole in the tests.

Some of the mutants planted in the publish script:

- any branch may publish, where only `main` should
- an empty page is accepted
- a folder name from the far side is used unchecked
- a failed copy is ignored
- a refusal leaves the staging folder behind

The final count on the publish script was 75 planted, 75 caught. On the pages and their tests it was 94 planted, 94 caught.

## The counts before those

Those are the numbers after we fixed the counting.

Two rounds earlier, the page mutants read 66 of 66. Four of those had only ever been "caught" because the test hung on a button that could not be pressed and was stopped after 30 seconds. Our script counted a stop as a catch. No check had failed, because no check had run.

Two fixes:

- The mutation script counts a mutant as caught only when the test exits 1 with failed checks listed. Anything else is reported as stopped, and stopped is not caught. The next round read 88 of 93: 88 caught, those four stopped, and one plainly missed.
- The page test treats a button that cannot be pressed as a failed check, within three seconds.

All five were run again and caught.

The publish script had its own version of this: 68 of 70. The two misses were mutants that no longer applied, because the lines they changed had been rewritten. Reworded to fit the new lines, both were caught. Both lists were longer by the final round, at 75 and 94.

## And one more

A reviewer, reading cold, planted five mutants of their own in the publish script. Four went red. One got through: it makes the script print one extra, harmless line on every failure, and no test notices. It is cosmetic and it is on a list.

## The review

Two reviewers read the script and the pages cold, one of them for security and nothing else.

The security reviewer found nothing rated Medium or above. The other found five Mediums and ten Lows. Three of the five were in the script:

- a rehearsal of an undo did a real undo
- when the old front page could not be put back, the new pages were removed anyway, and the live page's links led nowhere
- a dropped connection lost the record of what the run had done

The five Mediums were fixed, each with a failing test first. Both reviewers then read the fixes, and neither had anything open at Medium or above.

## Red first

The publish test's first full run was 39 checks passed and 2 failed. The failure was real. When the script refused to publish, it left the staged pages behind on the server.

That run's output was not saved as a file at the time. It was copied later, word for word, from the session's transcript.

## What we took from it

- Decide what "caught" means before you count. Ours let a hang count.
- A mutation script needs three results: caught, missed, and did not run.
- When the code under test is rewritten, go through the mutant list again. A mutant that no longer applies shows up as a miss, or as a catch.
