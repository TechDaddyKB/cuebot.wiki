# TreatStream script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/treatstream/).*

Functions for C# (`Cb.Call`) and Python (a `cb` method each, or `cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

## treatstream.isConnected

Checks whether Cuebot is connected to TreatStream right now.

**Gives back:** true while connected, otherwise false.

**C#**


```csharp
var answer = await Cb.Call("treatstream.isConnected");
```

**Python**


```python
answer = cb.treatstream_is_connected()
```

## treatstream.sendTestEvent

Fakes a TreatStream treat inside Cuebot, so you can test your triggers. Nothing is sent to TreatStream and it works without a connection.

| Value | In Python | What to put in |
| --- | --- | --- |
| `kind` | `kind` | Optional. Which event. Only "treat" exists, and it is the default. |

**Gives back:** true when the test treat was sent, false when the kind is unknown.

**C#**


```csharp
var answer = await Cb.Call("treatstream.sendTestEvent");
```

**Python**


```python
answer = cb.treatstream_send_test_event()
```
