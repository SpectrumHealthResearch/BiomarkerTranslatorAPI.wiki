## Endpoints
    
- /predicates
    - GET requests
    - Input 2 node classes
    - Output possible relationships between those nodes
    
- /query
    - POST requests
    - Request body consists of JSON representation of a query graph
        - The query graph is made up of an array of nodes and an array of edges, each of which
          will contain both internal and external node and edge identifiers, with external identifiers
          conforming to the Biolink entity and model terminology.
        - The query may also contain options such as number of results to return, or number
          of results to return per page.
    - "Answer" consists of KnowledgeGraph object containing relevant nodes
       and edges in the form of JSON-LD

## Input
- QueryGraph specifying the target relationships to search
- Provides node id of desired search term, as well as a placeholder node id to 
  identify the result node
- Provides placeholder edge ids associated with relationship terms that are
  to be searched
- Example: to find diseases associated with BRCA1, a node n00 would be labeled with
  the id for BRCA1, and a placeholder node n01 would be added to represent the result.
  One edge e00 would be provided with "causes" as the relationship.

## Output
- Return the QueryGraph
- Return edge bindings and node bindings
    - This consists of mappings between QueryGraph edges/nodes and KnowledgeGraph edges/nodes
- Return actual edges and nodes
    - Details about the edges and nodes that answer the query

## Notes
- Nodes and edges need to have ids internal to the result graph, and possibly also
  ids within the underlying storage graph
- Are there standard relationships that the ARAs will use to query (biolink)?
