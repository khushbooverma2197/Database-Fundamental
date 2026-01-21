Database Fundamentals – Conceptual Understanding
1. Why db.json is not suitable for real projects
While db.json (often used with JSON Server) is excellent for prototyping, it is unsuitable for production environments due to the following limitations: 
File-based Storage Limitations: Every time data is updated, the entire file must often be read and rewritten. This lacks the sophisticated indexing and caching mechanisms found in professional database engines.
Performance: As the data grows, search and retrieval times increase linearly. It cannot handle complex queries efficiently.
Scalability: It is designed for a single user/process. It cannot handle high volumes of traffic or horizontal scaling across multiple servers.
Reliability & Concurrency: db.json does not support "locking" mechanisms. If two users attempt to write to the file simultaneously, data corruption or loss is likely to occur. 
2. Ideal Characteristics of a Database System
A professional Database Management System (DBMS) offers much more than simple storage: 
Performance: The ability to execute queries quickly using indexing, query optimization, and efficient memory management.
Concurrency: Allowing multiple users to access and modify data at the same time without conflicts, usually managed through transactions.
Reliability: Ensuring that once data is saved, it remains available and consistent even in the event of a system crash.
Data Integrity: Enforcing rules (like unique IDs or data types) to ensure the accuracy and quality of the information stored.
Scalability: The capacity to handle increasing amounts of data and users, either by adding more power to a server (vertical) or more servers to a cluster (horizontal).
Fault Tolerance: The ability of the system to continue operating (or recover quickly) if a hardware or software component fails. 
3. Database Types and Use Cases
Databases are generally categorized into two main types: 
Relational Databases (RDBMS)
These store data in structured tables with predefined schemas. They use SQL (Structured Query Language) and focus on ACID (Atomicity, Consistency, Isolation, Durability) compliance. 
Real-World Use Cases:
Banking Systems: Where transaction accuracy and consistency are non-negotiable.
Inventory Management: Where complex relationships between products, suppliers, and orders must be tracked.
Examples: PostgreSQL, MySQL, Microsoft SQL Server. 
Non-Relational Databases (NoSQL)
These store data in flexible formats like documents, graphs, or key-value pairs. They are designed for high-speed growth and unstructured data. 
Real-World Use Cases:
Social Media Feeds: Handling vast amounts of unstructured data (likes, comments, posts) that change frequently.
Real-time Analytics: Storing large volumes of sensor data or user activity logs where speed is more critical than complex relationships.
Examples: MongoDB (Document), Redis (Key-Value), Neo4j (Graph)