Write the operator guide for recovering an interrupted import. The outline covering the
status check, retry behavior, recovery actions and result check is approved. The author is
Ada Byron. Use this excerpt from the service runbook and help text.

Run `import status JOB` to see the state, attempt count and last saved row. After each
accepted batch, the worker saves its last row. A timeout sets the state to WAITING on
attempts one and two. The worker retries after 30 seconds from the first unsaved row.
A timeout on attempt three sets the state to PAUSED. Fix the connection before running
`import resume JOB`. Resume starts a fresh attempt count and keeps the saved row.

A schema mismatch sets the state to BLOCKED on any attempt. The worker cannot retry.
Correct the input header and run `import validate JOB`. A failed check leaves the job
BLOCKED and prints the invalid column. A successful check changes the state to PAUSED.
Resume the job from that state. DONE means every batch was accepted. Compare the
accepted row count in `import summary JOB` with the input row count before closing the incident.
