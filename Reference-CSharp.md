# C# methods (CPH)

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/csharp/index/).*

![A Run C# code step in the action editor](https://techdaddykb.github.io/cuebot/assets/screens/actions-csharp-step.png)

In a **Run C# code** step you can use `CPH`, a toolbox of ready-made methods. `CPH.SendMessage("Hi!")` sends a chat message, `CPH.ObsSetScene("Gameplay")` switches your OBS scene, and so on. The names are the same as in Streamer.bot, so code written for Streamer.bot works in Cuebot.

New to code? Read [Writing code (C# and Python)](Scripting) first. It shows where the code goes and how a whole script looks. Every example on these pages goes inside `Execute()`:

```csharp
public class CPHInline
{
    public bool Execute()
    {
        // the example goes here
        return true;
    }
}
```

| Area | Methods |
| --- | --- |
| [Arguments, logging and random numbers](Reference-CSharp-Core) | 13 |
| [Actions and action queues](Reference-CSharp-Actions) | 12 |
| [Global and user variables](Reference-CSharp-Variables) | 35 |
| [Chat, OBS, speech and sounds](Reference-CSharp-Platforms) | 30 |
| [Twitch, YouTube and Kick accounts and moderation](Reference-CSharp-Streaming) | 21 |
| [Twitch rewards, chat, moderation and clips](Reference-CSharp-Twitchmore) | 44 |
| [Twitch polls, predictions, raids, rewards and Guest Star](Reference-CSharp-Twitchchannel) | 64 |
| [YouTube, Kick, Meld Studio, OBS filters and Parse](Reference-CSharp-Platformsmore) | 48 |
| [More OBS, and Streamlabs Desktop](Reference-CSharp-Obs) | 67 |
| [Quotes, points, credits, pronouns and Decks](Reference-CSharp-Content) | 41 |
| [Commands, groups and timers](Reference-CSharp-Management) | 55 |
| [Chat actions, custom events, other code and the keyboard](Reference-CSharp-System) | 13 |
| [Stream Deck, VTube Studio, Voicemod, Wave Link, Lumia, MIDI and T.I.T.S.](Reference-CSharp-Apps) | 75 |
| [What Cuebot does not support](Reference-CSharp-Unsupported) | 38 |

Python code has no `CPH`. It uses [script functions](Reference-Script-Functions) instead, which C# can use too.
