# Vitruvian Man

A warm Omarchy theme with dark windows: Leonardo's own drawing, on its old paper, moving with its own lines.

![The still picture](backgrounds/1-vitruvian-man.jpg)

[Watch the film, with sound (43 seconds, 4K)](https://youtu.be/G13Ze6EFvM8)

![The theme in use](preview.png)

## The moving background

A 20-second loop in Ultra HD (3840 × 2400, about 40 MB):

- The hatching fades and only the man in the square is left. The square draws itself.
- His arms and legs pass to the second pose, and the circle draws itself around him.
- He returns, and the whole sheet is complete again, exactly as in the still picture.

Every line is taken from a photograph of the sheet. Where a moving limb left a gap, it was closed with a piece of the same line. The paper and Leonardo's mirror writing never move.

## Install

```bash
omarchy theme install https://github.com/RootArtisan/omarchy-vitruvian-man-theme.git
```

Before you install:

- It holds only colors, one picture and one film, no programs.
- The man is drawn nude, as Leonardo drew him. Keep that in mind for a shared or work screen.
- The motion costs more power than a still picture, so you get the living drawing when plugged in and the longer battery life when not. Omarchy switches by itself. The loop has no sound.

## If something goes wrong

**The colors did not change everywhere.** Run `omarchy theme set vitruvian-man` again and reopen the app. Some apps read their colors only when they start.

**The background does not move.** Check that the laptop is on AC power, then pick the background again with `Super + Ctrl + Space`. If it is black: `omarchy restart shell`.

**The laptop gets warm or slow.** Keep the still picture: delete `~/.config/omarchy/themes/vitruvian-man/backgrounds/loops` and set the theme again.

## Remove it

```bash
omarchy theme set everforest
omarchy theme remove vitruvian-man
```

## Report a bug

[Report a bug](https://github.com/RootArtisan/omarchy-vitruvian-man-theme/issues/new?template=bug.yml) with the output of `omarchy version` and a picture of the screen. Check the picture for anything personal first.

## Credits

- Drawing: Leonardo da Vinci, *Vitruvian Man*, about 1490, Gallerie dell'Accademia, Venice. This theme is free and is not connected with or endorsed by the museum.
- Photograph: [Vitruvian Man by Leonardo da Vinci](https://commons.wikimedia.org/wiki/File:Vitruvian_Man_by_Leonardo_da_Vinci.jpg) by Paris Orlando, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Changes: cropped, ink strengthened, paper toned warmer and continued to the sides, lines animated. The picture and the film are shared under the same license, CC BY-SA 4.0.
- The drawing was not generated with AI. The program that moves its lines was written with AI.
- Colors by [@root.artisan](https://www.instagram.com/root.artisan/).

See this theme in motion, and our other themes: [rootartisan.com](https://rootartisan.com/vitruvian-man)
