# Rumble script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/rumble/).*

Functions for C# (`Cb.Call`) and Python (a `cb` method each, or `cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

## rumble.sendMessage

Sends a message in your Rumble chat. Only works while you are live on Rumble and signed in; otherwise it fails. Empty text is skipped.

| Value | In Python | What to put in |
| --- | --- | --- |
| `message` | `message` | What to say, like "Welcome to the stream!" |

**Gives back:** Nothing.

**C#**


```csharp
var answer = await Cb.Call("rumble.sendMessage", new { message = "Welcome to the stream!" });
```

**Python**


```python
answer = cb.rumble_send_message(message="Welcome to the stream!")
```
