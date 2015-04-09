## PatronManager Objects
* Ticketable Event
* Event Instance
* Venue

## Volunteers for Salesforce Objects
* Campaign (Volunteer RT) - One per TE, one per Season
* Volunteer Job - One per job type
* Volunteer Shift - One per EI
* Volunteer Hours

## Volunteers for PatronManager objects
* Campaign (Volunteer Prototype RT) - X per Venue
  * Venue - Lookup 
  * Event Start Time - Date/Time
* Volunteer Job (Prototype RT) - One per job type
  * Volunteer sees show? - Checkbox
* Volunteer Shift (Prototype RT) - One per Campaign (VP) with appropriate date offset 
  * Start time (offset from VPRT Event Start Time) - Date/Time (not new field)
* Campaign (Volunteer RT)
  * Ticketable Event - Lookup
* Volunteer Job
  * Event Volunteer Notes - Text Area
  * Volunteer sees show? - Checkbox
* Volunteer Shift
  * Event Instance - Lookup
* Ticketable Event
  * Duration - Number (2.2)
  * Volunteer Campaign - Lookup
  * Volunteer Notes - Text Area
* Event Instance
  * Volunteer Shift - Lookup