Write a guide for a teammate who wants the local report to include its title.
The author name is Ada Byron. Use the supplied source excerpt.

```python
# report.py
def render(rows, *, show_title=False):
    return (["Report"] if show_title else []) + rows

# preview.py
from report import render
print(*render(["Ready"]), sep="\n")
```
