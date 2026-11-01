# Rumble script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/rumble/).*

Functions for C# (`Cb.Call`) and Python (`cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

## rumble.sendMessage

Sends a message in your Rumble chat. Only works while you are live on Rumble and signed in; otherwise it fails. Empty text is skipped.

| Value | What to put in |
| --- | --- |
| `message` | What to say, like "Welcome to the stream!" |

**Gives back:** Nothing.

**C#**


```csharp
var answer = await Cb.Call("rumble.sendMessage", new { message = "Welcome to the stream!" });
```

**Python**


```python
answer = cb.call("rumble.sendMessage", message="Welcome to the stream!")
```
