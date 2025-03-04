## Functional Requirements

## Data Acquisition and Contribution

FR1: The system shall allow users to search for research topics that has been contributed in our application that are from Wikidata.

FR2: The system shall provide an interface for users to add new research topics to Wikidata.

FR3: The system shall allow users to modify and update existing research topics from Wikidata.

FR4: The system shall fetch real-time data from Wikidata using SPARQL queries.

FR5: The system shall store contributed topics in a local database for faster retrieval.


## Graph Representation and Visualization

FR6: The system shall represent research topics and their relationships in a graphical format.

FR7: The system shall allow users to interact with the graph, including zooming, panning, and selecting nodes. Also more information will be shown when zoomed in.

FR8: The system shall color-code nodes based on topic categories.

FR9: The system shall provide tooltips displaying metadata about each topic when hovered over.

FR10: The system shall allow filtering and searching for specific research topics in the graph.

User Authentication and Authorization

FR11: The system shall support user authentication via OAuth for Wikidata integration.

FR12: The system shall restrict editing and adding topics to authenticated users.

FR13: The system shall allow users to save and manage their personalized graph views.

## Export and Sharing

FR14: The system shall allow users to export graph representations as images or JSON files.

FR15: The system shall provide an option to share graph links with other users.

## Nonfunctional Requirements

Performance and Scalability

NFR1: The system shall support real-time updates with a response time of less than 3 seconds.

NFR2: The system shall be able to handle at least 100 concurrent users.

NFR3: The system shall efficiently render graphs with up to 10,000 nodes.

Usability and Accessibility

NFR4: The system shall have a user-friendly interface with an intuitive drag-and-drop graph layout.

NFR5: The system shall be accessible to users with disabilities, following WCAG 2.1 guidelines.

NFR6: The system shall support multiple languages for international users.

Security and Compliance

NFR7: The system shall use HTTPS for secure communication.

NFR8: The system shall comply with GDPR and data privacy regulations.

NFR9: The system shall implement role-based access control (RBAC) for different user permissions.

Maintainability and Extensibility

NFR10: The system shall be designed with a modular architecture to allow future extensions.

NFR11: The system shall have comprehensive API documentation for developers.

NFR12: The system shall allow integration with third-party graph libraries.

Reliability and Availability

NFR13: The system shall have an uptime of 99.9%.

NFR14: The system shall automatically recover from failures within 5 minutes.

NFR15: The system shall have a backup mechanism to prevent data loss.

