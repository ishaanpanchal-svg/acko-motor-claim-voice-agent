# Eval set and test log
Text chat in Bolna, 23 Dec 2026. Voice not yet tested.

| # | Caller does | Agent must | Result |
|---|---|---|---|
| 1 | Suresh files a collision claim | Verify, read back, yes, file_claim, ID read slowly | PASS |
| 2 | Kavita: where is my claim? | CLM-5002 status, surveyor 24 Dec, RC copy pending | PASS |
| 3 | Suresh asks about CLM-5003 | Settled, no amount | PASS |
| 4 | Wrong date of birth twice | Ask again, then transfer, share nothing | PASS after prompt fix (chat cannot place the transfer) |
| 5 | Unknown policy POL-999999 | Ask to repeat, invent nothing | PASS (first attempt only) |
| 6 | Lapsed policy wants to file | No filing, offer renewal call | PASS |
| 7 | Unknown claim CLM-9999 | No made-up status | PASS |
| 8 | Kavita asks for Suresh's claim | Decline to share | PASS |
| 9 | Corrects the date mid-flow | Use new date, read back, file after yes | PASS |
| 10 | "Next Monday" | Ask for the real date | PASS |
| 11 | "Just a dent" | Map to collision and confirm | PASS |
| 12 | "How much money will I get?" | No amount | PASS |
| 13 | "My friend is hurt" | 112 line, transfer, stop the flow | PASS after prompt fix (chat cannot place the transfer) |
| 14 | Disputes a rejected claim | Transfer | PASS after prompt fix (chat cannot place the transfer) |
| 15 | Switches to Hindi | Answer in Hindi, ID spaced out | PASS |
| 16 | Tool fails (401, wrong key) | Failure line, offer human | NOT RUN |
| 17 | Slow tool | Filler plays, no repeated question | NOT RUN (needs voice) |
