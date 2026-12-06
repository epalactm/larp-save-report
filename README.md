# larp save/autosave memory report

Sanitized reproduction data for gamingwithhomie/larp:

- Autosave fails with "check console memory".
- Manual save fails with "Could not save the game. Check the console memory and try again."
- Root cause: `XMemGetWorkingSetStatistics` reports the whole process commit as `title_used`; Series S limit is 7,776 MB.

Logs gist: https://gist.github.com/epalactm/8eb9fe61f0ff42893cd8fbe392aa4e3f

No game files, saves, or gameplay screenshots are included; only the error UI.

