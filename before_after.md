# Before & After — `find_free_port()` (lines 54–64)

## Bug 1 — Shadowing Python's built-in `type`

```diff
- family, type, proto, _, _ = addr
+ family, sock_type, proto, _, _ = addr
```

> **⚠️ WARNING**
> `type` is a Python built-in function. Overwriting it as a loop variable is bad practice and can cause unexpected behavior if `type()` is called anywhere in the same scope.

---

## Bug 2 — `s.close()` called before `s` is assigned

```diff
+ s = None
  try:
-     s = socket.socket(family, type, proto)
+     s = socket.socket(family, sock_type, proto)
      s.bind(("localhost", 0))
      s.listen(0)
      return s
  except OSError as e:
-     s.close()  # type: ignore[possibly-undefined]
+     if s is not None:
+         s.close()
      print(f"Socket creation attempt failed: {e}")
```

> **🚨 CAUTION**
> If `socket.socket(...)` itself throws an `OSError`, then `s` was **never assigned** — calling `s.close()` immediately after would raise a `NameError` and crash. The original code even had a `# type: ignore[possibly-undefined]` comment admitting mypy flagged this.

---

## Full View

### ❌ Before

```python
for addr in addrs:
    family, type, proto, _, _ = addr
    try:
        s = socket.socket(family, type, proto)
        s.bind(("localhost", 0))
        s.listen(0)
        return s
    except OSError as e:
        s.close()  # type: ignore[possibly-undefined]
        print(f"Socket creation attempt failed: {e}")
```

### ✅ After

```python
for addr in addrs:
    family, sock_type, proto, _, _ = addr
    s = None
    try:
        s = socket.socket(family, sock_type, proto)
        s.bind(("localhost", 0))
        s.listen(0)
        return s
    except OSError as e:
        if s is not None:
            s.close()
        print(f"Socket creation attempt failed: {e}")
```
