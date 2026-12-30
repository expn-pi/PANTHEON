# Pending items

Updated on 2026-12-30. These 13 subjects are what the documentation of this repository should have (decision). Each one says what exists and what is missing.

## For people in general

### 1. The presentation

- It exists, in `.github/README.md` (fact).
- The images come at the end, when the texts are ready (decision). A comment in the text marks the place of the GIF.
- To decide: whether it links to related projects, such as ProcessMeshSubdivisionsAndBlendshapes, which is not part of the system, but already links to it.

### 2. The programs of the system

- The list exists, in the presentation, under Current state (fact). Each program gets a link and, at most, a short description (decision).
- The server and the client get their links when their repositories are public (decision).

### 3. Privacy policy and terms of use

- Only the policy of PANTHEON Avatar Builder exists, in `Translators/AvatarBuilder/Privacy.md` (fact). Each new app will need its own, and the accounts will need terms of use.
- The root `README.md` is a temporary copy of that policy, because Google Play still links to it (fact). When the author says that Google Play uses the new address, the presentation moves from `.github/README.md` to the root `README.md`, in the place of the copy. It keeps its link to the policy, for whoever still opens the old address (decision).
- With that move, the links to the presentation and what `CLAUDE.md` says about these files are updated (decision).

## The notation

### 4. The specification

- It has begun, in `Docs/Notation.md` (fact). It has the rules for the file, what the values mean, the parts of a trait, the average, the asymmetry and the names. It also has the colors of the body, which the programs can already use, without waiting for the list of the traits (decision).
- **First, the list of the traits.** It will be made from the traits that already exist in PANTHEON Avatar Builder and in PANTHEON Zep Tepi, and from an analysis of the current notation of PANTHEON Avatar Builder (decision). Each project lists its own traits, and they are joined here (decision). PANTHEON Zep Tepi can only adopt the notation when this list is ready (fact).
- **The tree of the body parts and their weights.** They must be good from the beginning, because changing them later changes characters that already exist (decision).
- **`Curlyness` becomes `Curliness`** (decision). PANTHEON Avatar Builder was already asked to write only the new name and to keep reading the old one, which is in files that already exist (fact).
- **Asymmetry at more than one level.** To decide: how `Asymmetry` works when a part and the larger one that contains it both have it.
- **Height by part** (hypothesis): `Height` is always the total, and each part has a `Length`, which is its proportion. It needs tests in a program before it becomes a rule.
- **A format of its own** (hypothesis): the notation starts with JSON (decision). In the medium term, a simpler format could replace it, without quotes in the names and in the values, as long as it still reads the JSON files. JSON5 and Hjson already do something similar.
- **The size of the breasts.** When it enters the list of the traits, the breasts have the size of the value if `Gender` is -1. They shrink gradually until they disappear at 0, and do not exist from 0 to 1 (decision).
- **Files of a newer version.** To decide: whether a program refuses, shows with a warning or just shows a file of a version of the notation that it does not know. The programs made for version 1.0 already need this rule.
- **Age** (hypothesis). For now, the notation only describes adults (decision). A trait for the age would bring children and elderly people, but it is far from being a priority.

### 5. The reference values

- What -1, 0 and 1 mean, and how some traits must look with them, is in `Docs/Notation.md` (fact). The data about real people behind those rules is in `Docs/HumanData.md`, with the sources (fact).
- **Example characters for `Muscles`**, like those that `Fat` already has (decision). The author wants to check each one.
- **New data for the colors of the body.** The colors of the eyes do not come from measurements of real people (fact), so they will be researched again. The data of the skin and of the hair will also be redone, to be complete (decision). Everything goes in `Docs/HumanData.md`, and then the tables of the notation are revised, still with room for the style of each program (decision). PANTHEON Zep Tepi is waiting for the colors of the eyes (fact).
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

- What other people may do with the notation, the texts, the name and the logo. This repository has no license yet (fact).

## For coherence between the projects

### 11. Glossary and names

- The terms of the system, in English and in Portuguese, and the official name of each program.

### 12. Decisions of the system

- The decisions that apply to every program, each with its reason and its date, so that each project can tell whether it has fallen behind.

### 13. Official texts and images

- The description of the system in one sentence and in one paragraph, and the logo, for the READMEs of the other projects and the store pages.
