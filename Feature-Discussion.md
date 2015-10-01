### Follow-Up meetings

Make it possible to create a follow-up meeting, for which some properties of the current meeting (e.g. description, list of subscribers, ...) are copied, new default values for some properties (e.g. time + one week) are proposed and the option to transfer some agenda items (think of items that have been delayed or that need the attention of a second meeting) is given.

### Prefer line wrapping between icon and title for start page logo

By default the line will wrap between words if the title consists of multiple words.

```css
.meetling-start-logo span {
    white-space: nowrap;
}
```

### Recursive / container check for Endpoint.check_args()

```python
{
    'a': (str, [int]),
    'b': {'c': str, 'd': {'e': int}}
}
```