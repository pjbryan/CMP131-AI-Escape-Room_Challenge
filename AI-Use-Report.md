# AI Use Report

## Team Members

- PJ Bryan
-
-
-

## GitHub Copilot Prompts

Copy two or more prompts your team asked GitHub Copilot.

Note: I used Claude Code instead of GitHub Copilot for these prompts.

### Prompt 1

"lmk if i finally completed this lab, im i missing anything?"

### Copilot's Help

Claude said the three levels worked but peeped that I did not have my "attempt count" 

### What Our Team Changed or Verified

I asked Claude to make the Level 3 and Level 2 fixes. The Level 3 loop now uses `choice != "scan" and choice != "shutdown" and choice != "share"`, and the Level 2 messages now match the directions. I ran the program again to check that both levels still worked, and the test log was updated to match the new messages.

### Prompt 2

"cool, which line is that for the final message?"

### Copilot's Help

Claude pointed me to the final escape section (lines 130-134) and suggested adding a print statement there that displays the "attempts" variable.

### What Our Team Changed or Verified

I added `print("You used", attempts, "access-code attempts.")` after the success message. I ran the program with one wrong code and then 131, and the final message showed 2 attempts.

## Reflection

Answer in three to five sentences:

- How did Copilot help your team?
Claude helped me check for incomplete work.
- Did it provide a hint or try to provide too much code?
No, Claude hardly provided any code, just around 3 line changes. I believe it was mainly because it was a small program.
- How did your team test its suggestion?
I compared and contrasted Claude's changes to my own.
- What part of the program do all team members understand better now?
Well I did question ".lower". Claude explained that it just formatted my string to all lowercases. I initially thougth it was an append feature.

## Academic Responsibility

We reviewed, tested, and understand the code submitted by our team.

Team initials: PJ

