# Architecture

## Overview of the Architecture

### Architectural Style

This system adopts a layered architectural style.

**Justification:**
- Explain why this style fits your application
- Mention scalability, maintainability, separation of concerns, team size, etc.
- Briefly compare to alternatives you did not choose

---

## Domain Model

[Domain Model]
<img width="787" height="441" alt="Domain Model" src="https://github.com/user-attachments/assets/8f8f540b-d7a0-4849-bd19-da75f295280b" />
)
---

## Component Diagram

[Component Diagram] 

---

## ER Diagram

This application uses a relational database to persist data.

The ER diagram models the structure of the database, including entities, attributes,
and relationships.

[ER Diagram]

---

## Class Diagram

[Class Diagram]

---

## Design Patterns

---

## External Libraries

## Investigated Libraries
## Concordia Open Data API vs Google Calendar
### Concordia Open Data API
As an open data platform maintained by Concordia, the data it offers will likely be updated and accurate. The API is also able to provide extra information that would be useful for concordians specifically such as alternate building names: 
<img width="491" height="233" alt="image" src="https://github.com/user-attachments/assets/bb2d4a85-5578-4458-a155-28de3e374c5a" />

The API is open and free to use, requiring no authentication or licensing fees, which simplifies development and avoids long-term dependency on a commercial provider while also avoid privacy issues.

However, since the API is not designed specifically for navigating purposes, it will still need to be paired with a mapping/routing provider. Additionally, the API does not seem to allow seemless integration of existing student schedules. We would still need to manually create mock schedules just like with Google Calendar.
### Google Calendar
The Google Calendar API offers strong support for personalized scheduling, allowing students to access their class times directly from calendars they may already use. This can improve user experience by eliminating the need for manual schedule entry and enabling automatic updates when events change. The API also handles complex features such as recurring events, time zones, and synchronization, reducing the amount of scheduling logic we would need to implement.

Although it does not implicitly offer navigation capabilities, it can easily be paired with Google's mapping API to provide general city-wide navigation. Additional work will be needed to implement classroom location mapping, but Concordia's API is also subjected to this limitation. 

Potential cons of siding with Google would be the need of authenticating each user using OAuth, which increases implementation complexity and raises privacy and permission concerns. Google also imposes usage limit accordign the their platform policies. The limits are generally enough for short-term development, but would become real concerns in case of long-term dependency.

## Google Maps vs Mapbox
### Mapbox
Mapbox offers a higher level of customization, making it easier to control styling, colors, and layers inside our map. This would allow us to make our app accessible to a wider audience such as colorblind people. Their API also allows for easy 3D building integration.

While flexible, Mapbox requires more development effort compared to Google Maps. Features such as routing logic, indoor navigation, and advanced user interactions often need additional configuration or custom implementation. Their data accuracy depends heavily on OpenStreetMap contributions, which may vary in detail and completeness for indoor or campus-specific locations.

### Google Maps
Google Maps provides highly accurate and comprehensive mapping data, along with built-in services such as routing, directions, geocoding, and traffic-aware navigation. Its APIs are well-documented and relatively easy to integrate. Additionally, being one of the most popular mapping app guarantees its familiarity to most users. This popularity comes with user trust and reduced confusion when following directions.

Compared to Mapbox, Google offers less extensive customization options and higher usage cost. Their mapping API is also subjected to stricter usage quotas that limit flexibility and long-term support.