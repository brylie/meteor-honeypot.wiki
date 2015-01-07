Algorithm ideas
================

Timer
-----
Form submissions, time between page loads, etc.

Hammer
------
Number of page requests, 404s, brute-force login attempts, content IDs not in use

Score
-----
Events can be assigned arbitrary score values, which accumulate, or decrease based on events. 

Thresholds
----------
- block: block subsequent user input, do not return data, do not display templates, etc
- report: report log of suspicious activity to public bot monitoring network
- allow: designate user/session as safe