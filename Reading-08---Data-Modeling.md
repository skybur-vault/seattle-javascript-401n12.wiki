<table>
  <thead>
    <tr>
      <th>SQL - Structured Query Language</th>
      <th>NoSQL - Not only SQL</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Relational Database</td>
      <td>Non-Relational / Distributed Database</td>
    </tr>
     <tr>
      <td>Table-based</td>
      <td>Document-, key-value-, graph-, wide-column-based</td>
    </tr>
    <tr>
      <td>Strict Schema Definition</td>
      <td>No Schema or Dynamic Schema</td>
    </tr>
    <tr>
      <td>Vertically scalable, more power to hardware</td>
      <td>Horizontally scalable, more servers in the pool</td>
    </tr>
    <tr>
      <td>MySQL, Postgres, Oracle, Sqlite, MS-SQL</td>
      <td>MongoDB, BigTable, Redis, RavenDB</td>
    </tr>
    <tr>
      <td>Good for complex query intensive work</td>
      <td>Not so much, queries are not as powerful</td>
    </tr>
    <tr>
      <td>Not best for hierarchical data storage</td>
      <td>Better for it and used for Big Data applications due to JSON-like key-value pair-based storage</td>
    </tr>
    <tr>
      <td>Best for complex transactions / integrity</td>
      <td>Can handle transactiosn but not as scalable / less integrity</td>
    </tr>
    <tr>
      <td>Best industry support (standards)</td>
      <td>May rely on community support</td>
    </tr>
    <tr>
      <td>ACID (atomicity, consistency, isolation, durability)</td>
      <td>CAP (consistency, availability, partition tolerance)</td>
    </tr>
  </tbody>
</table>

## NoSql Data Modeling
- Compared by various non-functional criteria (scalability, performance, consistency), the main justification for using NoSQL over SQL.
- SQL is much older and based on the relation to the end-user, who is interested in aggregated information reporting.
- Software, as an end-user, is less interested in this aggregated reporting and schema-controlled consistency/integrity. Performance and scalability improves when these human end-user considerations(features) are removed.
- **Key-Value Pairs:** simplistic and powerful, poor at processing key-ranges.
- **Ordered Key-Value Pairs:** better with processing key-ranges and aggregation abilities, not great with value modeling.
- **BigTable:** models values as a map of maps of maps. 
- **Document Database:** Builds on BigTable with values with schemas of arbitrary complexity and database-managed indexes. 
- **Graph Data Models:** relates to ordered key-value pairs and document databases.
- NoSQL data modeling is more focused on application specific queries ("what questions do I have") as SQL is based more on ("what answers do I have").
- Relies on a deeper understanding of data structures.