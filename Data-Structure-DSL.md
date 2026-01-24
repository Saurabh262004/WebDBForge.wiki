# This is a reference page for the Data Structure DSL

The core concept of this DSL is working with `Nodes` to create, retrieve or restructure data.  
A `Node` can represent either data itself or a transformation of data.  

## Node Types

| NodeType | Description |
|----------|-------------|
|ConstNode | Contains unchanged data directly in a `node`. |
|GetNode   | Retrieves data from provided references. |
|CreateNode| Creates data via provided in-built methods. |
|ListNode  | Wraps provided data from multiple sources in a `list`. |
|DictNode  | Creates a `dict` with provided keys and values. |
|FunNode   | Can be evaluated to a node or a function call. |
|MapNode   | Maps a provided `FunNode` to given sources. |
|ZipNode   | Combines data in parallel to create `lists` or `dicts` with the provided build. |
|CallNode  | Retrieves data from return value of a function provided in references. |

---

## 1. `ConstNode`

> This node is used to contain unchanged data directly in the node.  
> When evaluated, this node will return whatever data it has held as is.

### Structure

```python
{
  "__node__": Literal["const"],
  "value": Any
}
```

### Example

```python
{
  "__node__": "const",
  "value": "Some Data"
}

# evaluation ->
"Some Data"
```

## 2. `GetNode`

> This node retrieves data from given references.

### Structure

```python
{
  "__node__": Literal["get"],
  "from": str, # reference key
  "access": list[str, int] | Node,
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

# evaluation ->
21

{
  "__node__": "get",
  "from": "ref2",
  "access": [3, "a"]
}

# evaluation ->
1

{
  "__node__": "get",
  "from": "ref2",
  "access": {
    "__node__": "const",  # <- Demonstration of nested nodes
    "value": 4
  },
  "unwrapIfSingle": True
}

# evaluation ->
7

```

## 3. CreateNode

> This node uses in-built methods to create data.

### Structure

```python
{
  "__node__": Literal["create"],
  "method": str, # one of the built-in methods
  "kwargs": dict[str, Any] | Node,
  "unwrapIfSingle": bool
}
```

### Available Methods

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

# evaluation ->
[0, 2, 4, 6, 8]
```

## 4. ListNode

> This node takes in data from multiple sources and wraps them in a list.

### Structure

```python
{
  "__node__": Literal["list"],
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

# evaluation ->
[["Some", "Example"], ["Data"]]

{
  "__node__": "list",
  "contents": [
    ["Some", "Example"],
    ["Data"]
  ],
  "unwrapChildren": True
}

# evaluation ->
["Some", "Example", "Data"]

{
  "__node__": "list",
  "contents": ["Some"],
  "unwrapIfSingle": True
}

# evaluation ->
"Some"

```

## 5. DictNode

> This node can resolve nested nodes in given keys and values fields to build a dict element

### Structure

```python
{
  "__node__": Literal["dict"],
  "keys": list[Node, str] | Node,
  "values": list[Node] | Node
}
```

### Example

```python
{
  "__node__": "dict",
  "keys": ["name", "id"],
  "values": {
    "__node__": "list",
    "contents": ["Someone", 123]
  }
}

# evaluation ->
{
  "name": "Someone",
  "id": 123
}
```

## 6. FunNode

> This node is Evaluated to another Node type or a function call.  
> If it's evaluated as a Node, it then further evaluates the resulting node and returns it.  
> If it's evaluated as a function call, it returns the result of the function call.

### Structure

```python
{
  "__node__": Literal["fun"],
  "__type__": Literal[NodeType],
  "__source__": Any | Node,
  "fun": str, # reference key,
  "args": list[Any] | Node,
  "kwargs": dict[str, Any] | Node,
  ...
}
```

## 7. MapNode

> This node maps a `FunNode` to all the provided Sources.

### Structure

```python
{
  "__node__": Literal["map"],
  "sources": list[Any | Node] | Node,
  "fun": FunNode
}
```

## 8. ZipNode

> This node conbines data in parallel to create a set of `list` or `dict` with provided structure.

### Structure

```python
{
  "__node__": Literal["zip"],
  "sources": dict[str, Node] | Node,
  "build": dict[str] | list[str] | Node
}
```

### Example
```python
references = {
  "ref1": ["a1", "a2", "a3"],
  "ref2": ["b1", "b2", "b3"],
  "ref3": ["c1", "c2", "c3"]
}

{
  "__node__": "zip",
  "sources": {
    "a": {
      "__node__": "get",
      "from": "ref1"
    },
    "b": {
      "__node__": "get",
      "from": "ref2"
    },
    "c": {
      "__node__": "get",
      "from": "ref3"
    }
  },
  "build": [
    "a",
    "b",
    "c"
  ]
}

# Evaluation ->
[
  ["a1", "b1", "c1"],
  ["a2", "b2", "c2"],
  ["a3", "b3", "c3"]
]

{
  "__node__": "zip",
  "sources": {
    "a": {
      "__node__": "get",
      "from": "ref1"
    },
    "b": {
      "__node__": "get",
      "from": "ref2"
    },
    "c": {
      "__node__": "get",
      "from": "ref3"
    }
  },
  "build": {
    "aPlace": "a",
    "bPlace": "b",
    "cPlace": "c"
  }
}

# Evaluation ->
[
  {
    "aPlace": "a1",
    "bPlace": "b1",
    "cPlace": "c1"
  },
  {
    "aPlace": "a2",
    "bPlace": "b2",
    "cPlace": "c2"
  },
  {
    "aPlace": "a3",
    "bPlace": "b3",
    "cPlace": "c3"
  }
]

```

## 9. CallNode

> This is a node used to get a functions return value.

### Structure

```python
{
  "__node__": Literal["call"],
  "func": str, # reference key for a function
  "argsType": Literal["positional"] | Literal["kwargs"],
  "args": dict[str, Any] | list[Any] | Node,
  "unwrapIfSingle": bool
}
```

### Example
```python
references = {
  "mul": lambda a, b: a * b
}

{
  "__node__": "call",
  "func": "mul",
  "argsType": "kwargs",
  "args": {
    "a": 10,
    "b": 5
  }
}

# Evaluation ->
50

```
