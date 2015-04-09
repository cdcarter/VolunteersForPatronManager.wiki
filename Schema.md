# PatronManager Objects
* Ticketable Event
* Event Instance
* Venue

# Volunteers for Salesforce Objects
* Campaign (Volunteer RT) - One per TE, one per Season
* Volunteer Job - One per job type
* Volunteer Shift - One per EI
* Volunteer Hours

# Volunteers for PatronManager objects
* Campaign (Volunteer Prototype RT) - X per Venue
  * Venue
  * Event Start Time
* Volunteer Job (Prototype RT) - One per job type
  * Volunteer sees show?
* Volunteer Shift (Prototype RT) - One per Campaign (VP) with appropriate date offset 
  * Start time (offset from VPRT Event Start Time)
* Campaign (Volunteer RT)
  * Ticketable Event
* Volunteer Job
  * Event Volunteer Notes
* Volunteer Shift
  * Event Instance
* Ticketable Event
  * Duration
  * Volunteer Campaign
  * Volunteer Notes
* Event Instance
  * Volunteer Shift