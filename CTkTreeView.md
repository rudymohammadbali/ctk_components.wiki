## Preview

![ctk_Treeview_1](https://github.com/rudymohammadbali/ctk_components/assets/63475761/b326858b-01c4-40cb-a0de-734d9f503292)
![ctk_Treeview_2](https://github.com/rudymohammadbali/ctk_components/assets/63475761/fa5c2e7b-d390-4a35-9aa0-352d573a4ff0)

## Example usage
```python
# CTkTreeView
data = [
    {
        'name': 'Item 1',
        'children': ['Subitem 1', 'Subitem 2', {"name": "Subitem 3", "children": ["Sub-subitem 1", "Sub-subitem 2"]}]
    },
    'Item 2',
    {
        'name': 'Item 3',
        'children': ['Subitem 3']
    }
]
tree_view = CTkTreeView(master=app, items=data) # This will create a tree view with the specified data.
tree_view.pack(pady=20, padx=20, fill="both", expand=True) # This will pack the tree view into the app.
```

## Arguments
### CTkTreeView
| Parameter | Description |
| --- | --- |
| `master` | Set parent window |
| `items` | The data or items should be inserted to treeview, takes lists and dict |