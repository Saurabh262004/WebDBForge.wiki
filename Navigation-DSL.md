# This is a reference page for the Navigation DSL

This DSL is mainly used for navigation in `BeautifulSoup` / `Tag` objects from `bs4`.

## Nav Types

| Nav Type | Supported Keys | Description |
|----------|----------------|-------------|
|function  | \_\_nav\_\_, data, name, select, exclude, unwrap, then, args, kwargs | Executes a provided `bs4` method and returns the result. |
|method    | \_\_nav\_\_, data, name, select, exclude, unwrap, then, args, kwargs | Executes a provided method from data and returns the results. |
|property  | \_\_nav\_\_, data, name, select, exclude, unwrap, then | Returns provided data objects property. |
|dictAccess| \_\_nav\_\_, data, name, select, exclude, unwrap, then | Returns value of the key provided from data. |

## Keys

| Keys | Values | Description |
|------|----------|-------------|
| \_\_nav\_\_ | `Literal["function", "method", "property", "dictAccess"]` | Defines the dict as one of the `Nav` nodes. |
| data | `Any` | Contains data on which the operations defined in other keys will be performed on. |
| name | `str` | Contains the identifier of function / method / property or dict key in dictAccess Nav. |
| args | `list[Any] \| Nav` | Positional arguments for functions / methods. If a Nav is provided, it will be evaluated before passing. |
| kwargs | `dict[str, Any] \| Nav` | Keyword arguments for function / methods. If a Nav is provided, it will be evaluated before passing. |
| select | `list[int]` | Defines which items to return from a result if the result is a list. |
| exclude | `list[int]` | Defined which items to exclude from a result. If select is defined, exclude is applied to the selected items. |
| unwrap | `Literal['shallow', 'recursive']` | Unwraps result if defined, once if set to 'shallow', multiple times until only one items remains if set to 'recursive'. |
| then | `n-d list[Nav] \| Nav` | Contains a Nav or an N dimensional list of Navs that perform operations on the result of the parent nav. |
