# Wells
The modern branch supports vertical wells that penetrate through the whole domain.
For a simple vertical well, a single 3-value "node" entry is allowed.
The third coordinate does not mean anything but has to be there.

Example
```yaml
Wells:
  well:
    name: INJ
    radius: 0.1
    nodes:
      -95 -45 0

```