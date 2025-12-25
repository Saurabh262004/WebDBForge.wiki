# This is a reference page for the Data Structure DSL

The core concept of this DSL is working with `Nodes` to create, retrieve or restructure data.  
A `Node` can represent either data itself of transformation of data.  

## Node Types

| NodeType | Description |
|----------|-------------|
|ConstNode | Contains unchanged data directly in a `node`. |
|GetNode   | Retrieves data from provided references. |
|CreateNode| Creates data via provided in-built methods. |
|ListNode  | Wraps provided data from multiple sources in a `list`. |
|DictNode  | Creates a `dict` with provided keys and values. |
|ZipNode   | Combines data in parallel to create `lists` or `dicts` with the provided build. |
|CallNode  | Retrieves data from return value of a function provided in references. |

---

## 1. `ConstNode`

> This node is used to contain unchanged data directly in the node.  
> When evaluated, this node will return whatever data it has held as is.

### Structure

```python
{
  "__node__": "const",
  "value": Any
}
```

### Example

```python
{
  "__node__": "const",
  "value": "some data"
}

# -> "some data"
```

## 2. `GetNode`

> This node retrieves data from given references.

### Structure

```python
{
  "__node__": "get",
  "from": str, # reference key
  "access": list[str | int] | Node,
  "unwrapIfSingle": bool
}
```

### Example

```python
references = {
  "ref1": 21,
  "ref2": [
    3,
    5,
    2,
    { "a": 1 },
    [7]
  ]
}

{
  "__node__": "get",
  "from": "ref1"
}

# -> 21

{
  "__node__": "get",
  "from": "ref2",
  "access": [3, "a"]
}

# -> 1

{
  "__node__": "get",
  "from": "ref2",
  "access": {
    "__node__": "const",  # <- Demonstration of nested nodes
    "value": 4
  },
  "unwrapIfSingle": True
}

# -> 7

```

## 3. CreateNode

> This node uses in-built methods to create data.

### Structure

```python
{
  "__node__": "create",
  "method": str, # one of the built-in methods
  "kwargs": dict[str, Any] | Node,
  "unwrapIfSingle": bool
}
```

### available methods:

| MethodName | Parameters | Description |
|------------|------------|-------------|
| range      | start: `int`, end: `int`, step: `int` | Returns a list from standard python range |

### Example

```python
{
  "__node__": "create",
  "method": "range",
  "kwargs": {
    "start": 0,
    "end": 10,
    "step": 2
  }
}

# -> [0, 2, 4, 6, 8]
```

## 4. ListNode

> This node takes in data from multiple sources and wraps them in a list.

### Structure

```python
{
  "__node__": "list",
  "contents": list[Node, Any] | Node,
  "unwrapChildren": bool,
  "unwrapIfSingle": bool
}
```

### Example

```python
{
  "__node__": "list",
  "contents": [
    ["Some", "Example"],
    ["Data"]
  ]
}

# -> [["Some", "Example"], ["Data"]]

{
  "__node__": "list",
  "contents": [
    ["Some", "Example"],
    ["Data"]
  ],
  "unwrapChildren": True
}

# -> ["Some", "Example", "Data"]

{
  "__node__": "list",
  "contents": ["Some"],
  "unwrapIfSingle": True
}

# -> "Some"

```
