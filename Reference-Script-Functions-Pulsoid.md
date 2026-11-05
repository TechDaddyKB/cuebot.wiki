# Pulsoid script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/pulsoid/).*

Functions for C# (`Cb.Call`) and Python (a `cb` method each, or `cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

## pulsoid.isConnected

Checks whether Cuebot is connected to Pulsoid (heart rate) right now.

**Gives back:** true while connected, otherwise false.

**C#**


```csharp
var answer = await Cb.Call("pulsoid.isConnected");
```

**Python**


```python
answer = cb.pulsoid_is_connected()
```
