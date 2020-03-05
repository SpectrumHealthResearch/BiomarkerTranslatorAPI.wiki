1. Create Swagger/OpenAPI _.yaml_ file.
1. Prepare technology stack for production deployment.
1. Reformat data into graph db to create nodes for diseases, drugs etc. **WE MAY STAY WITH RDBMS**
    - Need to define general (type) and specific (relation) edge
      types for use in query and return graph node bindings and edge bindings
    - Format so that we can return the exact data needed for the KnowledgeGraph
        - Node: id, uri, name, type, description, symbol, node attributes
        - Edge: id, type, relation, source id, target id, defined date/time,
          source, confidence, weight?, publications, evidence type, qualifiers,
          negated, edge attributes
    - Tables containing nodes should include only information about the specific disease, drug.
      EDGE tables should contain information about publications identifying the relationships
1. Refactor to accept queries in the form of QueryGraph objects
    - Error handling to verify valid input
    - Need to write a parser for the QueryGraph to "restate the question" into something
      our get_data function can consume
    - Handle query options 
    - Internal node and edge ids will be retrieved from the QueryGraph for use
      in return graph's node and edge bindings
    - QueryGraph will specify the type of relationship to search for - need to
      be able to search by specific relationship type
1. Refactor to output results according to output specifications
    - Associate internal ids with nodes and edges for lookup dictionary (bindings)
    - Adapt database queries to capture all response information
    - Return top-level metadata such as datetime response was generated, number of results, etc.
    - Return QueryGraph
    - Return result object data such as message id, EdgeBindings, NodeBindings, etc.
    - Return KnowledgeGraph
        - Node list
        - Edge list
