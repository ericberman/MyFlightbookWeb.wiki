# MyFlightbook Database

Note: you can reference a map of the database architecture for MyFlightbook [in SVG Form](https://myflightbook.com/logbook/public/Opensource/Database%20model.svg) or [in PDF Form](https://myflightbook.com/logbook/public/Opensource/Database%20model.pdf).

There are a lot of tables, and I won't go into each one here, but there are 3 key clusters: Users, Flights, Aircraft.

## Users

The Users table is the hub of just about everything.  While there is a unique (GUID) based PKID for each user, the workhorse column is "username", which is generated from on the initial email address used to create the account.  Pretty much everything else in the database ultimately ties to a user, via this column, so you'll see this in the center of the database chart.

## Flights
Flights are obviously what MyFlightbook is ultimately about; it's actually a fairly simple table.  Most of the data for a given flight is in each flight row; the three exceptions are linked videos, telemetry, and flight properties.  Doing the properties outside of the core columns keeps the number of flight columns manageable.

Each flight is associated with a user and an aircraft, and it is via the aircraft that each flight gets many of its characteristics.

## Aircraft
The aircraft for a flight encapsulates a lot of information about the flight, primarily via the associated model table.  The model (and it's associated category/class table) determines things like the category/class of the flight, whether it was tailwheel or high performance or turbine, etc.
