# Script functions

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/script-functions/index/).*

![A Run Python code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-python-step.png)

Script functions are Cuebot's own tools for code. **C# and Python can both use them.** Each one has a name, like `speech.speak`, and takes named values, like `text`.

```csharp
// C#: await the call; the answer is JSON
var answer = await Cb.Call("speech.speak", new { text = "Hello!" });
```

```python
# Python: no await needed, and every function has its own method
answer = cb.speech_speak(text="Hello!")
```

In C#, `Cb.Call` works in plain C# code. Inside a Streamer.bot-style `CPHInline` class, use the [`CPH` methods](Reference-CSharp) instead. See [Writing code (C# and Python)](Scripting) for whole examples.

## In Python

In Python every function is also a method of `cb`, named after it in Python style: `vtubestudio.moveModel` is `cb.vtubestudio_move_model(...)`, and its value `positionX` is `position_x`. Values marked Optional can be left out; the others can also be given in order, like `cb.twitch_send_message("Hi!")`. A value of `None` counts as left out. `cb.call("vtubestudio.moveModel", positionX=0.5)` still works too.

`help(cb.vtubestudio_move_model)` in your code prints a method's help. For completion in a code editor such as VS Code, download [cuebot.pyi](https://techdaddykb.github.io/cuebot/reference/script-functions/cuebot.pyi) and put it next to your script.

## Areas

| Area | Functions |
| --- | --- |
| [Actions](Reference-Script-Functions-Actions) | 1 |
| [Arguments](Reference-Script-Functions-Args) | 4 |
| [Game controllers](Reference-Script-Functions-Controllers) | 7 |
| [Credits](Reference-Script-Functions-Credits) | 4 |
| [Crowd Control](Reference-Script-Functions-Crowdcontrol) | 3 |
| [Desktop](Reference-Script-Functions-Desktop) | 3 |
| [DonorDrive](Reference-Script-Functions-Donordrive) | 3 |
| [Elgato](Reference-Script-Functions-Elgato) | 15 |
| [Emotes](Reference-Script-Functions-Emotes) | 3 |
| [Global variables](Reference-Script-Functions-Globals) | 6 |
| [Goals](Reference-Script-Functions-Goals) | 6 |
| [GoXLR](Reference-Script-Functions-Goxlr) | 20 |
| [Groups](Reference-Script-Functions-Groups) | 9 |
| [Heart rate](Reference-Script-Functions-Heartrate) | 1 |
| [Hotkeys](Reference-Script-Functions-Hotkeys) | 2 |
| [HypeRate](Reference-Script-Functions-Hyperate) | 1 |
| [Keyboard and mouse](Reference-Script-Functions-Input) | 2 |
| [Kick](Reference-Script-Functions-Kick) | 10 |
| [Log](Reference-Script-Functions-Log) | 1 |
| [Lumia Stream](Reference-Script-Functions-Lumia) | 13 |
| [Meld Studio](Reference-Script-Functions-Meldstudio) | 19 |
| [MIDI](Reference-Script-Functions-Midi) | 12 |
| [mtion studio](Reference-Script-Functions-Mtion) | 5 |
| [Now playing](Reference-Script-Functions-Nowplaying) | 2 |
| [OBS](Reference-Script-Functions-Obs) | 5 |
| [OBSBOT](Reference-Script-Functions-Obsbot) | 8 |
| [Pally.gg](Reference-Script-Functions-Pally) | 2 |
| [Points](Reference-Script-Functions-Points) | 13 |
| [PolyPop](Reference-Script-Functions-Polypop) | 2 |
| [Pronouns](Reference-Script-Functions-Pronouns) | 1 |
| [Pulsoid](Reference-Script-Functions-Pulsoid) | 1 |
| [Quotes](Reference-Script-Functions-Quotes) | 8 |
| [Remote instances](Reference-Script-Functions-Remote) | 3 |
| [Rumble](Reference-Script-Functions-Rumble) | 1 |
| [Streamlabs Desktop](Reference-Script-Functions-Slobs) | 2 |
| [Speech](Reference-Script-Functions-Speech) | 10 |
| [Spending](Reference-Script-Functions-Spending) | 6 |
| [Spotify](Reference-Script-Functions-Spotify) | 2 |
| [Steps](Reference-Script-Functions-Steps) | 4 |
| [Stream Deck](Reference-Script-Functions-Streamdeck) | 9 |
| [StreamElements](Reference-Script-Functions-Streamelements) | 7 |
| [Streamlabs](Reference-Script-Functions-Streamlabs) | 2 |
| [Streamloots](Reference-Script-Functions-Streamloots) | 2 |
| [Subathon](Reference-Script-Functions-Subathon) | 9 |
| [Text](Reference-Script-Functions-Text) | 1 |
| [TipeeeStream](Reference-Script-Functions-Tipeeestream) | 2 |
| [T.I.T.S.](Reference-Script-Functions-Tits) | 9 |
| [Import and export](Reference-Script-Functions-Transfer) | 1 |
| [TreatStream](Reference-Script-Functions-Treatstream) | 2 |
| [Twitch](Reference-Script-Functions-Twitch) | 118 |
| [User variables](Reference-Script-Functions-Uservars) | 7 |
| [Voice control](Reference-Script-Functions-Voicecontrol) | 10 |
| [Voicemod](Reference-Script-Functions-Voicemod) | 14 |
| [VTube Studio](Reference-Script-Functions-Vtubestudio) | 10 |
| [Wave Link](Reference-Script-Functions-Wavelink) | 25 |
| [Webhooks](Reference-Script-Functions-Webhooks) | 2 |
| [WebSocket](Reference-Script-Functions-Websocket) | 13 |
| [YouTube](Reference-Script-Functions-Youtube) | 25 |
