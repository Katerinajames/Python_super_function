
---

# bird.py

A Python program showing inheritance, with a `SongBird` class that inherits from `Bird`.

### How It Works

`Bird` starts with `hungry = True`. The first `eat()` prints `Aaaah ...` and sets it to `False`, so the second prints `No, thanks!`. `SongBird` calls `super().__init__()` to get the `hungry` attribute, adds its own `sound`, and inherits `eat()` without rewriting it. Its own `sing()` method prints the sound.

### Features

- Inheritance with `class SongBird(Bird)`
- Calling the parent constructor with `super().__init__()`
- Inherited and new methods

### How to Run

```bash
python bird.py
```

### Example

```

Aaaah ...
No, thanks!

hiiiiii
Aaaah ...
No, thanks!
```
