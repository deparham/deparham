# Analytics portal automation

**Status:** In use at iTOi (private)  
**Stack:** Python, Playwright, Excel, Ubuntu

## The problem
Setting up new client stores in the analytics portal meant entering each location by hand, and device alerts were scattered through email.

## What I built
- A Playwright script that bulk-adds store locations to the portal from an Excel file.
- Cross-validation spreadsheets to check people-counting accuracy.
- In progress: a live device health register that reads camera, server and data alerts from a mail folder and tracks them in one place, running on an Ubuntu VM.

## Result
Store setup that used to be manual now runs from a spreadsheet.

[Back to portfolio](README.md)
