# HypeRate script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/hyperate/).*

Functions for C# (`Cb.Call`) and Python (`cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

## hyperate.isConnected

Checks whether Cuebot is connected to HypeRate (heart rate) right now.

**Gives back:** true while connected, otherwise false.

**C#**


```csharp
var answer = await Cb.Call("hyperate.isConnected");
```

**Python**


```python
answer = cb.call("hyperate.isConnected")
```
