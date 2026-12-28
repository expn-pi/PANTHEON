# The notation

This document defines how a character is described in a `.pa` file, so that any program can read it and write it. It is a draft: it only has the rules already settled, and they may still change until version 1.0 is published. What is missing is in [Pending.md](Pending.md), and the idea behind the notation is in the [presentation](/.github/README.md).

It is based on the notation that PANTHEON Avatar Builder already uses, and PANTHEON Zep Tepi will adopt it.

## The file

A `.pa` file is a JSON text with the description of one character:

```json
{
  "Portable Avatar Version": "1.0",
  "CharacterDescription": {
    "Height": { "Value": "0.25" },
    "BodyShape": {
      "Fat": { "Value": "-0.5" }
    }
  }
}
```

- Each trait has a `Value`, from -1 to 1. 0 is the middle of the scale and the default, so what is not in the file is worth 0.
- Numbers are written in quotes.
- A value out of the scale is shown as the closest end of it: 1.4 is shown as 1. The file keeps the original value until the person changes it.
- `Portable Avatar Version` is the version of the notation. It changes only when programs made for the previous version would read the new files wrongly. New traits do not change it.

## The principles

- **A program does not need to know the others.** Everything that it needs to read a character is in the file and in this document. What each program can show is in its own README.
- **What a program does not know is not an error.** It ignores that part and shows the rest of the character.
- **A program changes only what the person changed.** Everything else goes back to the file as it was, including what the program does not know and what it shows in a simpler way. For example, a program with only two drawings may show a `Gender` of 0.3 as masculine, but the file keeps 0.3 until the person changes the gender in it.
- **A value calculated from others only exists when this document says which one prevails.** Otherwise, two programs could read the same file in different ways.

A simple test for every program: opening a file and saving it without changing anything must give back the same character.

## Traits and parts

Traits are grouped by what they describe. `BodyShape`, for example, has `Fat` and `Muscles`, and `SkinColor` has `Melanin` and `Hue`.

A trait can have a different value in each part of the body. The trait comes first, with its general value, and the parts go inside it:

```json
"Fat": {
  "Value": "0.236",
  "Head": { "Value": "-0.2" },
  "LowerBody": { "Value": "0.7" }
}
```

- The parts form a tree, which is the same for every program and is still being defined. A part can have smaller parts inside it: `Calf` inside `Legs`, and `Legs` inside `LowerBody`.
- Each part is inside only one other. The parts of a level cover the whole part that contains them, and none overlaps another.
- Parts are optional. A program that does not know a part uses the value of the larger one that contains it.

### The two sides

A part with two sides can have an `Asymmetry`, which is how much each side differs from the value of the part. It is positive when the right side has more, and the right side is always the character's own:

```json
"Legs": {
  "Value": "0.2",
  "Asymmetry": { "Value": "0.01" }
}
```

- The right side is the value of the part plus the asymmetry: 0.21. The left side is the value minus the asymmetry: 0.19.
- If one side passes the end of the scale, it stops there, and the other side takes what keeps the average equal to the value of the part.

## The average of the parts

Each part has a weight, and the value of a larger part is the weighted average of the parts inside it. This way, a program that only knows the general value still shows a good summary of the character.

In the example of the previous section, with the weights 1 for `Head`, 6 for `UpperBody` and 4 for `LowerBody`, chosen only to illustrate:

```
Fat = (1 * -0.2 + 6 * 0 + 4 * 0.7) / 11 = 0.236
```

- A part that is not in the file is worth 0, like `UpperBody` here.
- A program that changes a part also updates the values above it, up to the general one.
- The weights are the same for every program, and are being defined together with the tree.

### When the average does not match

A program that does not know the parts changes only the general value, and the average stops matching it. The larger part prevails: to show the character, each part moves the same fraction of the way that it still has to the end of the scale.

For example, when `Fat` goes from 0.236 to 0.8, it covers 0.738 of the way that it had to 1: (0.8 - 0.236) / (1 - 0.236). `Head`, at -0.2, had 1.2 to go, so it moves 0.738 * 1.2 = 0.886 and is shown at 0.69. When the value goes down, the calculation is the same, but towards -1.

| `Fat` becomes | `Head` | `UpperBody` | `LowerBody` |
|---|---|---|---|
| 0.236 (as in the file) | -0.2 | 0 | 0.7 |
| 0.8 | 0.69 | 0.74 | 0.92 |
| -0.5 | -0.68 | -0.60 | -0.31 |
| 1 | 1 | 1 | 1 |

- The average matches the larger part again, and no value leaves the scale. When the larger part is 1, all its parts are 1.
- The adjustment is only for showing the character. The parts stay in the file as they are, so nothing is lost if the general value goes back.
- When the person changes a part in this situation, the program writes all the parts of that trait as they are shown, and updates the values above them.

## Names, new traits and new parts

- Names are in English and are registered in this document, so that two programs never use the same name for different things. The list is still to be made.
- A program may test a trait that is not registered yet, but its name and its meaning may still change. They are only guaranteed after the trait is registered here.
- After version 1.0 is published, a name never changes its meaning, because the files that already exist depend on it.
- A new trait can be added at any time. If it is physical, it uses the continuous scale from -1 to 1, with 0 as the middle and the default. It must also stay right when a program that does not know it changes the other traits.
- A part can be divided into smaller ones at any time, because together they form its value. A new part beside the ones that already exist, or a different weight, needs a new version of the notation, because it would change characters that already exist.

## The colors of the body

The skin, the hair and the eyes have their own colors: `SkinColor`, `HairColor` and `EyeColor`. Each one has the same two traits:

- `Melanin` is the amount of pigment. It goes from the lightest color, at -1, to the darkest, at 1.
- `Hue` is the tint of that pigment. It goes from yellowish, at -1, to reddish, at 1.

For example, these eyes are green:

```json
"EyeColor": {
  "Melanin": { "Value": "-0.5" },
  "Hue": { "Value": "-1" }
}
```

The tables have the reference colors. For the values between them, the colors are interpolated.

These colors are approximate. Each program can use similar ones, to suit its lighting and its style. Only the meaning of the values has to stay the same: the eyes of the example are green in every program.

### Skin

| `Melanin` | `Hue` -1 | `Hue` 0 | `Hue` 1 |
|---|---|---|---|
| -1 | `#E6CCA1` | `#E6B8A1` | `#E6AAA1` |
| 0 | `#B8996B` | `#B2886B` | `#B27B6B` |
| 1 | `#33220F` | `#331A10` | `#341811` |

### Hair

| `Melanin` | `Hue` -1 | `Hue` 0 | `Hue` 1 |
|---|---|---|---|
| -1 | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| -0.75 | `#C0C57B` | `#CC954E` | `#EE8549` |
| 0 | `#877841` | `#593301` | `#A44316` |
| 0.75 | `#3C2D1D` | `#26140A` | `#300D00` |
| 1 | `#000000` | `#000000` | `#000000` |

### Eyes

| `Melanin` | `Hue` -1 | `Hue` 0 | `Hue` 1 |
|---|---|---|---|
| -1 | `#5C9A97` (blue-green) | `#5A8CB8` (blue) | `#8D99A4` (gray) |
| -0.5 | `#6F8B45` (green) | `#8B7B4A` (hazel) | `#8C7566` (grayish brown) |
| 0 | `#976A1F` (amber) | `#6E4524` (brown) | `#7A3A22` (reddish brown) |
| 1 | `#2B1E0E` (almost black) | `#22130B` (almost black) | `#28100B` (almost black) |

With very little pigment, the eyes are blue, and not white like the hair. The row at -0.5 is needed because a direct mix of blue and brown would be gray, instead of green or hazel.
