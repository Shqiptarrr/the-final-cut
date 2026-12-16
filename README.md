<div align="center">

# The Final Cut

**A third-person thriller for Windows · Solo entry in the 2026 Epic AI MegaJam**

[Watch 38 seconds of gameplay](https://youtu.be/BB8XjgkYs2s) · [Windows demo on itch.io](https://rhaevon.itch.io/the-final-cut) · [2026 Epic AI MegaJam entry](https://itch.io/jam/2026-epic-ai-megajam/rate/5371240)

[![The illuminated Art Deco cinema at the start of The Final Cut. Watch the gameplay video.](images/cinema.jpg)](https://youtu.be/BB8XjgkYs2s)

</div>

It’s too early to go home, so you and Lisa decide to catch a movie. You go for popcorn. The screen cuts to black. When you wake up, Lisa is gone.

Find her bracelet, learn the rhythm of the traps and look for a way to change the maze.

## Why I made The Final Cut

I made this game in four days for the **2026 Epic AI MegaJam**. The theme was *Director’s Cut*, and I wanted to give the player a director’s power to change what happens next. What would it feel like to edit a room while you were still standing in it?

That idea shaped both halves of the game. At the cinema, the first cut happens to you. One moment you’re sharing an evening with Lisa, and the next you’re alone. In the maze, you get to make the next cut yourself.

At the edit bay, press **E** to trigger **RE-CUT**. The gate behind you closes, a laser shuts down and a new route opens. The way back is gone. Where do you go now?

| The walk to the cinema | Inside the maze | The second take |
| :---: | :---: | :---: |
| ![Lisa and the player walking to the cinema](images/lisa.jpg) | ![The player approaching a red-lit crossing](images/maze.jpg) | ![The edit bay after triggering RE-CUT](images/recut.jpg) |

## Design notes

- **Two kinds of danger.** Red lasers cost health. Violet rewind gates cost progress. The gate near the bracelet flashes once a second. Cross while it’s lit and you return to the entrance with your health and clue intact.
- **One cut, several changes.** A Blueprint event coordinates the route change with the laser’s light and damage. Testing through the next pulse cycle helped verify that the beam stayed off and the crossing remained safe.
- **From cinema to maze.** The blackout hides the scene change. As the player wakes up, the picture comes back into focus and the maze soundtrack takes over.

## Windows demo

> **Compatibility note.** The original jam launcher (`MyProject.exe`) is unsigned. Windows blocked it during a recent launch check. If your system blocks it, keep your security settings in place and [watch the gameplay video](https://youtu.be/BB8XjgkYs2s).

1. Download [the free Windows build on itch.io](https://rhaevon.itch.io/the-final-cut) (781 MB).
2. Extract the entire ZIP, keeping the folders together.
3. Open `MyProject.exe` in the extracted folder.

I playtested the jam build on Windows 11 in November 2026. It contains flashing lights and scenes of suspense.

## Production

I entered the November 12–15, 2026 jam as **Rhaevon**, a solo developer. I designed the maze, directed the cinematic sequences and playtested the full route.

| Area | Tools and contributions |
| --- | --- |
| Gameplay | Unreal Engine 5.8.4, Blueprints, Epic’s Third Person template and mannequin animations |
| Development assistance | ChatGPT and Codex for scripting, Blueprint logic, dialogue and testing |
| Art | Meshy for characters and street scenery, OpenAI image generation for the menu |
| Audio | ElevenLabs for character voices and music |
| Gameplay video | OBS for capture and FFmpeg for editing |

This repository is a portfolio showcase. The playable jam build is hosted on itch.io. The Unreal project and raw assets are private.
