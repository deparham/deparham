# monday.com to SharePoint sync

**Status:** In progress  
**Stack:** Python, Microsoft Graph API, monday.com API, SharePoint

## The problem
Every new customer project in monday.com needed a matching folder in SharePoint, made by hand, and files had to be copied across.

## What I built
- First built a working Power Automate prototype (create folder, rename sync, file upload sync).
- Dropped it because it needed Premium licences for every user.
- Now building a small self-hosted Python service instead. A button on a monday.com item creates the folder and uploads the files through the Microsoft Graph API, into a dedicated SharePoint site with one folder per board and one subfolder per item.

## Result
Same result as the Power Automate version without the licence cost.

[Back to portfolio](README.md)
