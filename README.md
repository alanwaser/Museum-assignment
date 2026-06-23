Museum Navigator
A Java program that models a museum as a graph, implementing pathfinding and exhibit allocation algorithms.
Overview
The museum is represented as a graph where rooms are nodes and doorway connections are edges. The program allocates exhibits to rooms while satisfying theme, size, visitor, and path constraints.
Features

Graph-based museum representation using HashMaps
BFS pathfinding to find valid routes between rooms
Mermaid diagram generation for visualising the museum layout
Recursive backtracking exhibit allocation algorithm
Theme consistency enforcement within rooms
CSV exhibit data parsing

Building
Open in IntelliJ and build normally, or compile with:
bashjavac -d out src/uk/ac/aber/cs21120/museum/solution/*.java
Usage
Run the Museum class. Use allocateExhibits() to assign exhibits to rooms and getAllocation(roomName) to query placements.
Project Structure
src/
└── uk/ac/aber/cs21120/museum/solution/
    ├── Museum.java
    ├── Room.java
    ├── Exhibit.java
    ├── Connection.java
    └── Task4Tests.java
Algorithm Notes

Task 1 — HashMap graph with bidirectional room connections
Task 2 — Mermaid diagram via StringBuilder, HashSet deduplication
Task 3 — BFS pathfinding with doorway width constraint, O(r+c)
Task 4 — Recursive backtracking allocation, worst case O(r^e)

Author
Alan Antony — CS21120, Aberystwyth University (2025-2026)
