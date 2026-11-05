# VNyan sub-actions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/sub-actions/vnyan/).*

![Adding a sub-action: on the Actions page, click + Sub-action and search for it](https://techdaddykb.github.io/cuebot/assets/screens/actions-sub-action-picker.png)

## Send to VNyan

Sends a message to VNyan that runs your node graph: every "API Message" node with the same name starts, for example to throw something at your model or change an expression.

| Setting | What to put in |
| --- | --- |
| **Action name** | The name you typed into the API Message node in VNyan, for example Wave. Capital letters matter. |
| **Values** | Optional extra values the node can use, one name=value per line, for example user=%user%. |

<small>Type id: `vnyan.send`</small>
