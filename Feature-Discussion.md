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