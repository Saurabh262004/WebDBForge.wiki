# This is a reference page for the Navigation DSL

This DSL is mainly used for navigation in `BeautifulSoup` / `Tag` objects from `bs4`.

## Nav Types

| Nav Type | Supported Keys | Description |
|----------|----------------|-------------|
|function  | \_\_nav\_\_, data, name, select, exclude, unwrap, then, args, kwargs | Executes a provided `bs4` method and returns the result. |
|method    | \_\_nav\_\_, data, name, select, exclude, unwrap, then, args, kwargs | Executes a provided method from data and returns the results |
|property  | \_\_nav\_\_, data, name, select, exclude, unwrap, then | Returns provided data objects property |
|dictAccess| \_\_nav\_\_, data, name, select, exclude, unwrap, then | Returns value of the key provided from data |
