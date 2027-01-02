# Pending items

Updated on 2027-01-02. These 14 subjects are what the documentation of this repository should have (decision). Each one says what exists and what is missing.

## For people in general

### 1. The presentation

- It exists, in `README.md` (fact).
- The images come at the end, when the texts are ready (decision). A comment in the text marks the place of the GIF.
- To decide: whether it links to related projects, such as ProcessMeshSubdivisionsAndBlendshapes, which is not part of the system, but already links to it.

### 2. The programs of the system

- The list exists, in the presentation, under Current state (fact). Each program gets a link and, at most, a short description (decision).
- The server and the client get their links when their repositories are public (decision).

### 3. Privacy policy and terms of use

- Only the policy of PANTHEON Yetziat exists, in `Translators/Yetziat/Privacy.md` (fact). Each new app will need its own, and the accounts will need terms of use.

### 14. The page on the web

- A page published by GitHub Pages, which also serves as a portfolio (decision). It is free for public repositories, and runs JavaScript, which the `.md` files on GitHub do not (fact).
- Its first content is the eye that changes color with three controls (decision). It already exists, in `Docs/EyeColors.html` (fact).
- To decide: whether it shows only the system or also the other projects of the author, and in which repository it stays.

## The notation

### 4. The specification

- It has begun, in `Docs/Notation.md` (fact). It has the rules for the file, what the values mean, the parts of a trait, the average, the asymmetry and the names. It also has the colors of the body, which the programs can already use, without waiting for the list of the traits (decision).
- **First, the list of the traits.** It will be made from the traits that already exist in PANTHEON Yetziat and in PANTHEON Zep Tepi, and from an analysis of the current notation of PANTHEON Yetziat (decision). Each project lists its own traits, and they are joined here (decision). PANTHEON Zep Tepi can only adopt the notation when this list is ready (fact).
- **The tree of the body parts and their weights.** They must be good from the beginning, because changing them later changes characters that already exist (decision).
- **`Curlyness` becomes `Curliness`** (decision). PANTHEON Yetziat was already asked to write only the new name and to keep reading the old one, which is in files that already exist (fact).
- **Asymmetry at more than one level.** To decide: how `Asymmetry` works when a part and the larger one that contains it both have it.
- **Height by part** (hypothesis): `Height` is always the total, and each part has a `Length`, which is its proportion. It needs tests in a program before it becomes a rule.
- **A format of its own** (hypothesis): the notation starts with JSON (decision). In the medium term, a simpler format could replace it, without quotes in the names and in the values, as long as it still reads the JSON files. JSON5 and Hjson already do something similar.
- **The size of the breasts.** When it enters the list of the traits, the breasts have the size of the value if `Gender` is -1. They shrink gradually until they disappear at 0, and do not exist from 0 to 1 (decision).
- **Files of a newer version.** To decide: whether a program refuses, shows with a warning or just shows a file of a version of the notation that it does not know. The programs made for version 1.0 already need this rule.
- **Age** (hypothesis). For now, the notation only describes adults (decision). A trait for the age would bring children and elderly people, but it is far from being a priority.

### 5. The reference values

- What -1, 0 and 1 mean, and how some traits must look with them, is in `Docs/Notation.md` (fact). The data about real people behind those rules is in `Docs/HumanData.md`, with the sources (fact).
- **Example characters for `Muscles`**, like those that `Fat` already has (decision). The author wants to check each one.
- **New data for the colors of the body.** The data is first only collected, in `Docs/HumanData.md`, by the rules at its beginning. Then, for each color, it is decided how to describe it: with a scale from -1 to 1 or with another kind of information. Only after that are the tables of the notation revised, still with room for the style of each program (decision). The eyes, the hair and the skin do not need the same solution (decision).
  - **Eyes:** described in `Docs/Notation.md`, with `Melanin`, `Saturation` and `Scattering` (decision). What is left is to improve the colors of the tables, when there is an average for each eye color. Researchers may contribute with it one day (hypothesis). What was seen when the tables were compared with the irises of [Edwards 2016](https://utoronto.scholaris.ca/items/e442b2c6-933e-48ef-af0a-8caa6db6e9e6) (facts):
    - The tables have about twice the light of the photographs of its second camera.
    - In that same light, the average brown of East and South Asia is as light as the 0 of the tables, but less orange: `#6D433A`. The 0 was kept (decision).
    - The higher `Saturation` is, the more the green and the hazel go beyond what was measured.
  - **Hair:** the data is in `Docs/HumanData.md` (fact). To decide: how to describe the color. Three things seem to be enough (hypothesis): how light it is, how saturated it is, from ashen to red, and how many hairs are white. The notation still has nothing for the white hairs (fact). The best base for the tables seems to be the 26 locks measured in 1968, without the shine, which each program calculates on its own (hypothesis).
  - **Skin:** the data still has to be collected (decision). It must say which factors change the color, how much of each one people have, which color results from it, and how the color is distributed in that part of the body (decision). Only the most common variations and the extremes enter, and not what does not show in the color, such as genetics (decision). The measurements must include the darkest ones (decision).
- **What the models represent.** The weight and the percentage of body fat of the models of the programs will be estimated from their volume, from the average density of the tissues and from the difference between similar models (decision). The result feeds the conversion table.
- **A conversion table** (hypothesis), between the scales and what people use to describe each other: meters, kilograms, body fat percentage. It would also explain the scales to those who make programs.
- **Alternative notations** (hypothesis): with that table, a character could be described in those measures too. No program can interpret them well yet. To decide: whether they go in the file, which would make every program know them, or whether each program only converts them.

### 6. The clothes

- The common names of the pieces, and what a program does when it does not have one of them.
- These suggestions have not been discussed yet (hypothesis):
  - What exists only in a piece goes inside it, such as the dots of a dress, with their own color.
  - A choice is a field with a value, such as the closure of a sneaker: laces, zipper or velcro.
  - A piece outside the common names says which one it resembles, such as `"Monocle": { "Like": "Round Glasses" }`. This way, a program knows what to show in its place, which part of the body it covers, and when another piece replaces it.

### 7. Example characters

- `.pa` files, each one with images of how the programs show it.

## For those who make programs

### 8. How to write a translator

- What a program does with the traits that it does not know is already in `Docs/Notation.md` (fact). The minimum that it must understand is missing.
- Each program still has to say in its own README what it interprets (decision).

### 9. The hub

- The account shared by all the apps, what the hub keeps, and how an app connects to it.

### 10. License and use of the name

- What other people may do with the notation, the texts, the example code, the name and the logo. This repository has no license yet (fact).

## For coherence between the projects

### 11. Glossary and names

- The terms of the system, in English and in Portuguese, and the official name of each program.

### 12. Decisions of the system

- The decisions that apply to every program, each with its reason and its date, so that each project can tell whether it has fallen behind.

### 13. Official texts and images

- The description of the system in one sentence and in one paragraph, and the logo, for the READMEs of the other projects and the store pages.
