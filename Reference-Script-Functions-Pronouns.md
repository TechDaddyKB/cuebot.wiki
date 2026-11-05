# Pronouns script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/pronouns/).*

Functions for C# (`Cb.Call`) and Python (a `cb` method each, or `cb.call`). See [Script functions](Reference-Script-Functions) for how to use them.

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

## pronouns.get

Looks up the pronouns a Twitch viewer set on pronouns.alejo.io. Leave the user out for the person who triggered the action.

| Value | In Python | What to put in |
| --- | --- | --- |
| `user` | `user` | Optional. The viewer's Twitch login name, like "coolviewer42". Leave it out for the user of the trigger. |

**Gives back:** An object with display (like "She/Her"), subject, object, singular, altSubject and altObject. null when they set none or the site cannot be reached.

**C#**


```csharp
var answer = await Cb.Call("pronouns.get", new { user = "coolviewer42" });
```

**Python**


```python
answer = cb.pronouns_get(user="coolviewer42")
```
