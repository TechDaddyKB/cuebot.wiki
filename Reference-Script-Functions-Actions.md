# Actions script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/actions/).*

Functions for C# (`Cb.Call`) and Python (a `cb` method each, or `cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

## actions.run

Runs another action by its name and waits until it is done. It gets a copy of this action's variables. Fails when no action has that name.

| Value | In Python | What to put in |
| --- | --- | --- |
| `name` | `name` | The action's name as shown on the Actions page, like "Shoutout". Upper or lower case does not matter. |

**Gives back:** true when the action finished without errors, otherwise false.

**C#**


```csharp
var answer = await Cb.Call("actions.run", new { name = "Shoutout" });
```

**Python**


```python
answer = cb.actions_run(name="Shoutout")
```
