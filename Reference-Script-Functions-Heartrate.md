# Heart rate script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/heartrate/).*

Functions for C# (`Cb.Call`) and Python (a `cb` method each, or `cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

## heartrate.get

Gives you the newest heart rate reading from your heart rate monitor (through Pulsoid or HypeRate).

| Value | In Python | What to put in |
| --- | --- | --- |
| `source` | `source` | Optional. Where from: "Pulsoid", "HypeRate" or "Latest" (the newest from either). Default "Latest". |

**Gives back:** bpm (beats per minute), source and time of the reading. null when no reading has come in yet.

**C#**


```csharp
var answer = await Cb.Call("heartrate.get", new { source = "Latest" });
```

**Python**


```python
answer = cb.heartrate_get(source="Latest")
```
