# AI Escape Room Test Log

## Team Members

- PJ Bryan

Record what you predicted before running each test. Then record what the program actually displayed.

| Test | Input values | Predicted result | Actual result | Pass or needs revision? |
|---|---|---|---|---|
| Incorrect code, then correct code | Code: 100, then 131 | "ERROR! Wrong code, try again." then "The door has been unlocked." and "2 attempts were taken." | "ERROR! Wrong code, try again." then "The door has been unlocked." and "2 attempts were taken." | Pass |
| Temperature exactly 100 | Code: 131, Temperature: 100, then 75 | "Overheating." then asks for a new temperature; 75 is accepted as safe | "Overheating." for 100, then asked again; 75 was accepted and the program moved to Level 3 | Pass |
| Temperature exactly 50 | Code: 131, Temperature: 50 | No warning; 50 is accepted as safe and the program moves to Level 3 | No warning; 50 was accepted as safe and the program moved to Level 3 | Pass |
| Invalid choice, then valid choice | Code: 131, Temperature: 75, Choice: hack, then share | "Oops! That is not a valid choice. Please Try Again." then the share message reminding not to share passwords or private information with AI | "Oops! That is not a valid choice. Please Try Again." then "Preparing to share data... REMINDER: Never Share Your Passwords or Private Information with AI!" and the final escape message | Pass |
| Team-created test | Code: 131, Temperature: 49, then 99, Choice: scan | "Too cold." for 49, then 99 is accepted as safe; scan message and final escape message display | "Too cold." for 49, then 99 was accepted; scan message and final escape message displayed | Pass |

## Bug We Found

Describe one problem your team found while testing:

In Level 2, the if/elif/else statements and the new temperature input (lines 84-90) were not indented, so they were outside the while loop. When I entered an unsafe temperature like 100 or 49, the loop only repeated the print statement and displayed "Too cold or overheating. Enter a new temperature:" forever without ever asking for a new temperature. When I entered a safe temperature like 50, the program skipped the loop but still printed "Input the temperature again." and asked for the temperature a second time.

## How We Fixed It

Explain the change your team made:

I indented lines 84-90 by two spaces so the if/elif/else statements and the new temperature input are inside the while loop. Now an unsafe temperature displays "Too cold." or "Overheating." and asks for a new temperature, and the loop ends once the temperature is from 50 through 99. I reran all five tests and they passed.

