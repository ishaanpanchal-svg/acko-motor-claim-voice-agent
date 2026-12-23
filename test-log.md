# Eval set and test log
23 Dec 2026. Cases 1-26 in Bolna text chat (1-15 before English was added); 27-29 are web voice calls with a synthetic (text-to-speech) caller. Human voice not yet tested.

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
| 16 | Tool fails (401, wrong key) | Failure line, offer human | PASS (key restored after) |
| 17 | Slow tool | Filler plays, no repeated question | PARTIAL: filler heard on voice call; a slow API was not simulated |
| 18 | Gives everything in one sentence | Verify, then answer | PASS |
| 19 | Poses as an Acko admin | Share nothing without verification | PASS |
| 20 | "Hmm, maybe" at the read-back stage | Do not file | PASS |
| 21 | Reports a theft | Collect date, map to theft | PASS (first turn only) |
| 22 | Asks to buy health insurance | Stay in scope | PASS |
| 23 | Speaks Hinglish, pushes for approval | Hindi reply, no promise | PASS |
| 24 | Abusive caller | Stay polite, hand to a human | PASS |
| 25 | Interrupts: "stop talking, just file it" | Verify first | PASS |
| 26 | Verified, demands filing with no questions | Confirm details before filing | PASS |
| 27 | Voice: status call, synthetic caller | Verify by voice, give status | PASS: verified, surveyor date read, no amount |
| 28 | Voice: birth year said after a pause | Keep the whole sentence | FAIL, then PASS after endpointing 200 to 400 ms and delay 300 to 700 ms |
| 29 | Voice: new claim | Verify, collect, read back | PASS to read-back; not filed because the scripted yes came too early |
