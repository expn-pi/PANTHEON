# The notation

This document defines how a character is described in a `.pa` file, so that any program can read it and write it. It is a draft: it only has the rules already settled, and they may still change until version 1.0 is published. What is missing is in [Pending.md](Pending.md), and the idea behind the notation is in the [presentation](/README.md).

It is based on the notation that PANTHEON Yetziat already uses, and PANTHEON Zep Tepi will adopt it.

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

- Most traits have a `Value`, from -1 to 1, explained in [What the values mean](#what-the-values-mean). 0 is the default, so what is not in the file is worth 0.
- Numbers are written in quotes.
- A value out of the scale is shown as the closest end of it: 1.4 is shown as 1. The file keeps the original value until the person changes it.
- `Portable Avatar Version` is the version of the notation. It changes only when programs made for the previous version would read the new files wrongly. New traits do not change it.

## What the values mean

The goal is to represent real human diversity, including the extremes, without big differences between how each program shows the same file. When a rule leaves a doubt, choose what allows more people and characters to be represented.

Most traits have a value from -1 to 1, which says how the character must look. The exceptions come later in this section.

- **0 is the trait as it is in ordinary people**: what is most common among the adults of the character's gender, considering the whole planet, and not only one country. For example, a woman with `Height` at 0 is as tall as an ordinary woman, and a man is as tall as an ordinary man. An approximation is enough, as long as it is not idealized. 0 is not the middle between the extremes, and it cannot be calculated from them.
- **-1 and 1 are the extremes**: the least and the most of the trait that the program can show. They must reach at least what the table below says, so that the programs do not become too different from each other. Beyond that, they should be well exaggerated, as far as the program can build them and use them.
- **The other values change the appearance gradually and continuously.** From -1 to 1, a larger value always shows more of the trait. How fast it changes is up to each program: it can speed up and slow down, or change in any other way. A linear change, from -1 to 0 and then from 0 to 1, should be the first choice, because it makes the programs more similar.

How to build these appearances is up to each program. In this section, "must" is an obligation and "should" is advice.

This table describes how the character must look for each trait listed in it.

Only some traits are listed, and each row supposes that only its own trait was changed. The others stay at 0. When a row mentions people or characters, they are examples only of the trait of that row.

| Trait | -1 | 0 | 1 |
|---|---|---|---|
| Hair size | bald | the most common for the gender | huge wavy hair, wider than the shoulders and down to the middle of the thighs |
| `Fat`, the percentage of body fat | athletic, with very defined muscles and less body volume than at 0, like a marathon runner or Bruce Lee | ordinary, with a bit of a belly | at least close to 50%, like Goldlewis (Guilty Gear -Strive-), Rufus (Street Fighter), Earthquake (Samurai Shodown) and Ellie (Borderlands 2) |
| `Muscles`, their volume and not their definition | far less than in someone who never exercises: arms and legs so thin that the elbows and the knees stand out | ordinary | at least those of the most muscular heavyweight bodybuilding champion, in proportion to the height |
| `Height` | as short as [Chandra Bahadur Dangi](HumanData.md#height), the shortest adult ever recorded: about 0.55 m for a man and, in proportion, 0.51 m for a woman, and never a child | the most common for the gender | as tall as [Robert Wadlow](HumanData.md#height), the tallest adult ever recorded: about 2.7 m for a man and, in proportion, 2.5 m for a woman |
| `Gender` | an ordinary woman | neutral | an ordinary man |

### An example: the size of the hair

Imagine a character 1.7 m tall, with completely straight hair, which is `Curliness` at -1. With the size at -1, the hair has 0 cm. With the size at 1, it goes almost down to the floor, so it has almost 1.7 m. The size of the hair is always in proportion to the height. This example shows three things:

- **0 cannot be calculated from the extremes.** Their average would be about 85 cm, which is very long for a man and still long for a woman. Other traits work in a similar way, such as height, muscles and fat.
- **An extreme stops where it would no longer be useful.** There are people with hair much longer than their own height. But it would be hard to animate in a game, it would get in the way of a crowd in a film, and it would waste material in a 3D print. Each program decides where its extremes stop, as long as they are exaggerated and reach what the table says.
- **Many appearances depend on more than one trait.** The table describes the hair with `Curliness` at 0. With the size at 1, the hair only goes almost down to the floor if `Curliness` is at -1. If it is at 1, the hair is an enormous afro, wider than the shoulders. The same happens with the body, which depends on the gender, the height, the muscles and the fat.

### When a program does not reach the table yet

-1 and 1 are always the extremes of the program, even while they do not reach what the table says. For example, if the most muscular body that a program can show is the one of an ordinary athlete, that body is the 1, and the values between 0 and 1 go up to it. The README of the program says which extremes do not reach the table yet. This is only for what the program still cannot show, and not for a choice of style.

### The genders

A value has the same meaning for every gender, but the measure can change. With the hair size at -1, everyone is bald. With `Height` at 1, a woman is shorter than a man, in the same proportion as at 0.

`Gender` itself varies continuously, from feminine to masculine, but it does not follow the rules of 0 and of the extremes:

- **-1 is an ordinary woman and 1 is an ordinary man, with no exaggeration.** The other traits start from them. For example, a character with `Gender` at -1 and everything else at 0 must look like an ordinary woman.
- **0 is the neutral gender**, between the feminine and the masculine, even though it is not the most common. Just by looking at the character, it must not be possible to say for sure whether it is a woman or a man.

To leave this doubt, the neutral character:

- must not have breasts or an Adam's apple, because seeing one of them is enough to deduce the gender. The chest is another thing: it still gains volume with `Fat` and `Muscles`, but without the shape of breasts;
- must have the average height and the average hair size between a woman and a man, unless this makes it look like one of them;
- should start from a mix of the woman and the man. The mix alone is not enough: it still has small breasts and part of the Adam's apple, and it [tends to look like a man](HumanData.md#gender);
- should have a face that also leaves the doubt, if the faces of the program change with the gender.

What people put on or take off, such as clothes, makeup or a beard, is not part of these rules.

A program that does not have the neutral yet must show the values from -1 to 0 as a woman and the others as a man, without mixing them, and its README says so. The file keeps the original value.

### The other exceptions

- **The melanin of the hair:** the most common hair color is [black](HumanData.md#the-most-common-hair-colors), but 0 does not describe it. This exception exists because black is already obtained with the largest value of `Melanin`, which is 1, whatever the `Hue` of the hair is.
- **Traits without a scale:** some traits are only listed by name, such as the clothes. Their details may have a scale or not.

### The combinations

A program does not have to interpret every trait, and its README says which ones it does. But the traits that it interprets must appear in every character, and any combination of them must look right, with each trait still recognizable.

For example, with `Muscles` at -1, the body is almost only skin and bones if `Fat` is also at -1. If `Fat` is at 1, it has a very large belly, and the arms and the legs are still thin.

New characters should start with 0 in every trait that has a scale. This way, people only need to change the traits that they consider important to represent their character.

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
- A new trait can be added at any time. If it is physical, it uses the continuous scale from -1 to 1, explained in [What the values mean](#what-the-values-mean). It must also stay right when a program that does not know it changes the other traits.
- A part can be divided into smaller ones at any time, because together they form its value. A new part beside the ones that already exist, or a different weight, needs a new version of the notation, because it would change characters that already exist.

## The colors of the body

The skin, the hair and the eyes have their own colors: `SkinColor`, `HairColor` and `EyeColor`. Each one has its own traits:

- `Melanin`, in all of them, is the amount of pigment. It goes from the least, at -1, to the most, at 1.
- `Hue`, in the skin and in the hair, is the tint of that pigment. It goes from yellowish, at -1, to reddish, at 1.
- `Saturation` and `Scattering`, in the eyes, are explained in [Eyes](#eyes).

For example, these eyes are honey-colored:

```json
"EyeColor": {
  "Melanin": { "Value": "-0.25" },
  "Saturation": { "Value": "1" }
}
```

The tables have the reference colors. For the values between them, the colors are interpolated.

These colors are approximate. Each program can use similar ones, to suit its lighting and its style. Only the meaning of the values has to stay the same: the eyes of the example are honey-colored in every program.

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

Three traits describe the color of the iris. With all of them at 0, the eyes are brown, [the most common color in the world](HumanData.md#the-most-common-colors).

- `Melanin` is the amount of pigment. From -1 to 1, the eyes go from very light blue to blue, green, hazel, brown, dark brown and almost black.
- `Saturation` is how vivid the color is. It goes from grayish, at -1, to more vivid than [the eyes that were measured](HumanData.md#the-measured-colors), at 1.
- `Scattering` is how much the tissue at the front of the iris scatters the light. At -1, little light comes back from it, and the color is deep, because the back of the iris, dark in almost everyone, shows through. At 1, a lot of light comes back, and the color is pale.

`Melanin` alone already gives the best-known colors, so a simple program can interpret only this trait. The other two make variations of each color: blue eyes, for example, are gray with `Saturation` at -1, and light blue with `Scattering` at 1.

The effect of each trait depends on the others, so each combination has its own reference color. For example, with `Saturation` at 1, brown eyes become amber, and those with [almost no pigment](HumanData.md#the-eyes-with-almost-no-melanin) become lilac.

With `Scattering` at -1:

| `Melanin` | `Saturation` -1 | `Saturation` 0 | `Saturation` 1 |
|---|---|---|---|
| -1 | `#8A8B92` | `#7E8395` | `#A98187` (almost pink) |
| -0.75 | `#5C6165` (dark gray) | `#566570` (dark blue) | `#3B5676` |
| -0.5 | `#525952` | `#555C4C` (dark green) | `#4E5835` |
| -0.25 | `#4C473C` | `#53462E` | `#795925` |
| 0 | `#453733` | `#50231A` (reddish brown) | `#692E1D` |
| 1 | `#120E0D` | `#140B07` (almost black) | `#1B0D07` |

With `Scattering` at 0:

| `Melanin` | `Saturation` -1 | `Saturation` 0 | `Saturation` 1 |
|---|---|---|---|
| -1 | `#B2B7B9` | `#A7B9C2` (very light blue) | `#9891B4` (lilac) |
| -0.75 | `#898C8D` (gray) | `#798B96` (blue) | `#597CA0` (vivid blue) |
| -0.5 | `#7B807B` | `#788271` (green) | `#6F7C50` (vivid green) |
| -0.25 | `#726B5E` | `#776443` (hazel) | `#A78142` (honey) |
| 0 | `#62534A` | `#6E4128` (brown) | `#926029` (amber) |
| 1 | `#1E1917` | `#22130B` (almost black) | `#2E1A0B` |

With `Scattering` at 1:

| `Melanin` | `Saturation` -1 | `Saturation` 0 | `Saturation` 1 |
|---|---|---|---|
| -1 | `#C8CDD0` | `#BECBD2` | `#B9B4CC` |
| -0.75 | `#B0B4B5` (light gray) | `#A4B6C0` (light blue) | `#89ADCC` |
| -0.5 | `#A2A7A0` | `#A1A895` (light green) | `#9AA776` |
| -0.25 | `#9A9382` | `#A28E66` | `#C4A460` (yellowish) |
| 0 | `#8A7A6D` | `#94623E` (light brown) | `#B98144` |
| 1 | `#423832` | `#4A3022` (dark brown) | `#5A351C` |

With little pigment, the eyes are blue, and not white like the hair. The rows between -1 and 0 are needed because a direct mix of blue and brown would be gray, instead of green or hazel.

To get a color that is not in the tables, interpolate by each of the three traits, in any order. For example, `Melanin` at -0.6 is 60% of the way from -0.75 to -0.5, so the eyes are blue-green: 40% of the blue and 60% of the green.

The color described is the average of the whole iris. In real eyes, the color [changes from one point to another](HumanData.md#the-ring-around-the-pupil), so a program that shows the face up close can vary the traits inside the iris, as long as the average stays the same. For example:

- a little more `Melanin` around the pupil, for the ring that many green and hazel eyes have;
- less `Saturation` and more `Scattering` in some of the fibers, which become lighter and grayer than the rest.

For eyes of two different colors, each trait can have an [`Asymmetry`](#the-two-sides). For example, with `Melanin` at -0.375 and its `Asymmetry` at 0.375, the right eye is brown and the left one is blue.

The colors of the tables are estimates, because no study was found with [the average of each eye color](HumanData.md#what-is-still-not-known). They were compared with [the irises of 909 people](HumanData.md#the-measured-colors), without counting the light of the photographs. With `Saturation` from -1 to 0, most of them are almost the same as those of real eyes. The extremes reach or pass the limits of what was measured. The colors may change when there is better data, but the meaning of the values stays the same.

[EyeColors.html](EyeColors.html) is an example in JavaScript, which draws an eye from the three traits. To see it, download the file and open it in a browser.
