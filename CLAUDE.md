# Onshape MCP Server

## Running the Server

```bash
python -m onshape_mcp.server
```

## Project Structure

```
onshape_mcp/
├── server.py          # Main MCP server with tool definitions
├── api/               # Onshape API clients
│   ├── client.py      # HTTP client with OAuth Basic Auth
│   ├── documents.py   # Document/workspace/element navigation
│   ├── partstudio.py  # Part Studio operations
│   ├── variables.py   # Variable table management
│   └── edges.py       # Edge queries for fillets/holes
└── builders/          # Feature builders
    ├── sketch.py      # Sketch creation (lines, circles, rectangles)
    ├── extrude.py     # Extrude features
    ├── stepped_extrude.py  # Counterbore holes
    ├── thicken.py     # Thicken features
    ├── fillet.py      # Fillet features
    └── gear.py        # Spur gear generation
```

## Available MCP Tools

### Document Discovery
- `list_documents` - List documents with optional filtering (owned/created/shared)
- `search_documents` - Search documents by name
- `get_document` - Get document details
- `get_document_summary` - Get document with all workspaces and elements
- `get_elements` - List elements in a workspace
- `find_part_studios` - Find Part Studio elements by name pattern

### Part Studio Operations
- `get_features` - List all features in a Part Studio
- `get_parts` - Get all parts from a Part Studio
- `get_assembly` - Get assembly structure

### Sketch Creation
- `create_sketch` - Create sketch with multiple entities (lines, circles, rectangles)
- `create_sketch_rectangle` - Create rectangular sketch
- `create_sketch_line` - Create line segment
- `create_sketch_circle` - Create circle

### Feature Creation
- `create_extrude` - Extrude a sketch (add/remove/intersect)
- `create_hole` - Create hole from sketch (extrude remove)
- `create_stepped_extrude` - Create counterbore holes
- `create_thicken` - Thicken a sketch
- `create_fillet` - Fillet edges
- `create_gear` - Generate spur gear

### Edge Queries
- `get_edges` - Get all edges with geometry
- `find_circular_edges` - Find circular edges by radius
- `find_edges_by_feature` - Find edges from a specific feature

### Variables
- `get_variables` - Get Part Studio variables
- `set_variable` - Set/update a variable

## Common Workflow

Onshape uses a hierarchical ID structure:

1. **Document** (`documentId`) - Top-level container
2. **Workspace** (`workspaceId`) - Version/branch of the document
3. **Element** (`elementId`) - Part Studio, Assembly, or Drawing

Typical flow:
```
list_documents → get_document_summary → find_part_studios → create_sketch → create_extrude
```

## Onshape API

- Base URL: `https://cad.onshape.com`
- Auth: Basic Auth with access_key:secret_key (base64 encoded)
- All operations are async using httpx
