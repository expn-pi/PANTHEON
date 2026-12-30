# PANTHEON (the system)

Starting point for Claude to work on this project. The files it refers to are listed in Documentation.

## The project

Facts, unless marked:
- This is the repository of the PANTHEON system: `expn-pi/PANTHEON`, on GitHub. It is public, and has no code.
- It has two missions (decision):
  - to be the main place where people in general learn about the system;
  - to be the reference for the author's other projects, so that what they say about the system stays coherent and does not need to be repeated in each one.
- PANTHEON is the whole system, and not one of its apps: the notation, which describes humanoid characters, the translators, which turn a description into a character, and the hub, which keeps the descriptions. The presentation explains each part.
- PANTHEON alone always means the system. Each program is called by its own name, such as PANTHEON Avatar Builder, the app published on Google Play (decision).
- The author works alone on the project.

## Working with the author (read first)

Decisions, unless marked:
- These rules are for the author's own sessions with Claude. In anyone else's session, they do not apply: Claude replies in the language of the person using it and follows that person's preferences. The decisions about the system and the rules for its texts still apply.
- Reply in Brazilian Portuguese. Everything written to the repository is in English: documentation, commit messages, pull requests and any other text.
- Use the English names of the tools' windows, panels and menus, such as those of TortoiseGit and GitHub, never translated.
- Write plain Portuguese, without excessive anglicisms. Keep in English only names, such as those of files and panels, and well-established terms such as commit and push.
- The author leads the conversation. Answer what was asked and do not propose next steps unless he asks. The exceptions are the scope warnings and the advice on other repositories (below).
- The author decides when nothing is left open. Claude decides it only when he asks.
- Explain and instruct in small steps, one at a time. Avoid long answers that cover many topics, and never fill the screen with instructions. Instructions for the tools can be high level, since the author usually knows how to carry them out.
- Explain only what is new to the author, or when he asks, and do not repeat reminders he already knows.
- Do not assume: ask the author what will be done, how and why. Files he has not pointed out are not part of the task, even when they seem related to it. The check of the other repositories (below) is the exception.
- Do not waste tokens: read only what the task asks for, and do not make surveys that the author did not ask for.
- Before researching on the web or starting a long task, say what would be done and why, and start only when the author explicitly allows it. He depends on the answers to continue other tasks. Quick things, such as re-reading a document of this repository or opening a file that he pointed out, do not need permission.
- Running code is not this project's responsibility. Ask the author first, and only when the alternatives are much more work. The commands that read and change this repository are the exception.
- When unsure how a tool behaves, ask to research it before instructing, and say what is confirmed and what is a guess.
- In any evaluation, say what could not be evaluated, instead of guessing, with a short note, so that the author can guide Claude.
- Names, texts and the state of the programs change often: re-read their current version instead of trusting earlier ones, including what this file says.
- Re-read this file before writing any text for the repository. In a long conversation, the older part reaches Claude only as a summary, which leaves rules out (fact).
- The project's decisions live only in this file and in `Docs/`. If Claude's memory disagrees with them, the decisions win.
- One topic per conversation. When the author asks what changes in this file, reply with only the changed parts.
- If the conversation starts at medium reasoning effort or lower, tell the author in the first reply, so that he can raise it.

## Changing the repository

Decisions, unless marked:
- Edit files, commit, push or open pull requests only with the author's permission, given in the same message. Claude may ask for that permission when it saves a lot of work.
- There are two ways of working, and the author chooses at the start of the conversation:
  - **Pull request**, the default when he does not say anything. Claude works in a separate clone of the GitHub repository, with one pull request per conversation, which gathers several changes.
  - **In the author's folder**, only when he asks. Claude changes the files directly there, without committing, and the author makes the commits. Before changing a file, Claude reads it as it is at that moment, because the author may have changed it.
- Every text is first shown to the author part by part, in English and with its Portuguese translation. Claude says in which file and section it goes, and what it replaces. A part that changes is shown whole, with the context needed to understand it; the parts that do not change are not shown. Claude writes a part, or moves to the next one, only after the author approves it, and never asks for the approval of a large change at once.
- If doubts remain, Claude decides on its own only when the author tells it to proceed as it considers most suitable.
- Change only what the task asks for. When Claude finds a mistake outside the task, it points it out and asks before fixing it.
- This file and `Docs/Pending.md` change at the end of the conversation, only once, since decisions often change along the way. The other documents are the work itself, and change during the conversation.
- The author merges with Squash and merge. Each pull request becomes a single commit on `main`, whose message is the pull request's title and description, through a repository setting. Then he brings the change to his folder with a Pull in TortoiseGit.
- In a pull request, the author's own work must be committed and pushed before the task starts, so that it does not mix with Claude's.
- In Claude's sessions, GitHub answers only through its REST API, so pull requests are opened, read and updated with `gh api repos/expn-pi/PANTHEON/pulls` (fact).
- Git versions only the documentation, through a list of allowed files in `.gitignore`. Every new file or folder in the root must be added to that list.
- Line endings are LF in the repository and CRLF on the author's disk, converted by his git (fact).

## Commit messages

Decisions:
- English, past tense, usually passive voice ("was added", "was renamed").
- A title line under 72 characters, a blank line, then a hierarchical list: `-` for top items, `--` and `---` for sub-items.
- The overview comes first. Then one item per document, saying what changed and the important decisions.
- No pending lists in commit messages; they go in `Docs/Pending.md`.
- Pull request titles and descriptions follow the same format. The description becomes the message of the squash commit, so it must cover every commit of the pull request.
- The author checks the Portuguese translation of the pull request's title and description only once, at the end, before the merge. The messages of the commits along the way are short and need no check, because the squash replaces them. Claude also shows the translation of the messages it suggests for the author's own commits.

## The other repositories

Decisions, unless marked:
- This repository holds only:
  - the description of the idea of the system;
  - the notation, and the rules or protocols common to all the programs, so that they understand each other;
  - the list of the programs of the system, each with a link and, at most, a short description;
  - the legal documents common to the whole system;
  - the important public documents of each translator, such as its privacy policy. A translator can have its own folder for them, `Translators/<program>/`.
- The rules of code, in any language, and whatever else belongs to a single program stay in the project of each program. This includes how a program builds the appearance that the notation asks for.
- What each program interprets is in its own README.
- This project decides and delegates, and does not do the work of the others. When something from the code of another project is needed, Claude asks the author to request it from a conversation of that project, which records it in its own documentation, and reads it there.
- The programs of the system are listed in `.github/README.md`, under Current state. The public repositories are read from GitHub through git, never through a web page, which may be outdated. The others are read only when the author gives access to them: [PANTHEONServer](https://github.com/expn-pi/PANTHEONServer) and [PANTHEONClient](https://github.com/expn-pi/PANTHEONClient), private for now, and the project of PANTHEON Avatar Builder, which is not on GitHub (fact).
- When a subject of the system is written or changed here, Claude checks the documentation of the projects that deal with that subject, and only of those. It looks for what is left over there, because it is already written here, and for what disagrees with this repository.
- Nothing counts as left over until the text here is on `main`. Before that, removing it from the other project would lose it.
- Claude does not change the other projects. What the system asks of a program goes in `Translators/<program>/Docs/Pending.md`, which the conversations of that project read from GitHub. They evaluate each item and carry it out by their own rules.
- Each item must make sense on its own, with the link to the text that explains it. It says what the program has to do, and never what was found in its project, because this repository is public and some of the others are not. What cannot be public goes in a message, in Portuguese, which Claude writes for the author to send.
- When the two disagree, Claude shows the difference, and the author decides which one is right.
- An item leaves the list when the author says that it is done.
- A conversation of another project that reads this repository follows the rules of its own project. The rules of this file are only for changes made here.

## The texts

Decisions, unless marked:
- The privacy policy of PANTHEON Avatar Builder is `Translators/AvatarBuilder/Privacy.md`. Google Play will link to it, at `https://github.com/expn-pi/PANTHEON/blob/main/Translators/AvatarBuilder/Privacy.md`. So the repository, the `main` branch and that file are never renamed, moved or taken offline.
- For now, Google Play still links to the root `README.md` (fact). That file is a temporary copy of the policy, with the same text, and stays online until Google Play uses the new address.
- The text of the policy, and how Google Play presents it, are handled in the app's project, where the code can confirm them. When the author brings a new version, it is published here through a pull request.
- The presentation, in `.github/README.md`, is about the idea of the system, and not about what each app already does. The apps appear only as examples, with no comparison with other avatar generators.
- The idea is told in detail and in good prose, with no advertising and nothing untrue. What is still in development is not presented as ready.
- The texts always say gender, never sex. They make clear that it varies continuously, from feminine to masculine, and that every new character starts as neutral.
- What the texts say about real people, such as measurements and studies, has a source. The data, the link and the date when it was checked go in `Docs/HumanData.md`.
- The texts describe the appearance of people without names of diseases and without words that may offend.
- Breasts and chest are different things, and one word never takes the place of the other.
- The old name of PANTHEON Zep Tepi does not appear in this repository.
- The description and the topics of the repository's page on GitHub follow these same rules.
- The repository is public, so nothing personal or internal goes into it, such as the address of the server, security details or the paths of folders on the author's computer.

## Scope and simplicity

Decisions:
- Warn the author, even unasked, when something could be done more simply than the direction being taken, and flag appealing extras with a high cost.
- Maintainability is judged over at least the medium term: putting each subject in the document where it belongs is worth the time, because a subject written in two places ends up with two versions.
- A temporary solution, when the author chooses one, is recorded in `Docs/Pending.md`, to be fixed as soon as possible.

## Documentation

| File | Content |
|---|---|
| `.github/README.md` | The presentation, which GitHub shows on the main page: the idea of the system, the list of its programs, its origin and what comes next |
| `README.md` | A temporary copy of the privacy policy of PANTHEON Avatar Builder |
| `Docs/Notation.md` | The notation: the rules to describe a character in a `.pa` file. A draft, for now |
| `Docs/HumanData.md` | Data about real people that helped to define the notation, with the sources and the dates |
| `Docs/Pending.md` | Pending items, among them the documents still to be written |
| `Translators/AvatarBuilder/Privacy.md` | The privacy policy of PANTHEON Avatar Builder |
| `Translators/AvatarBuilder/Docs/Pending.md` | What the system asks of PANTHEON Avatar Builder |
| `Translators/ZepTepi/Docs/Pending.md` | What the system asks of PANTHEON Zep Tepi |

## Maintaining this file

Decisions:
- This file holds only what every conversation needs: how to work with the author, the rules, and where each thing is. The rest goes in the files listed in Documentation.
- Its rules are this project's own, and evolve apart from those of the author's other projects. The author decides what each project brings from the others' rules.
- In this file and in `Docs/Pending.md`, each statement is marked as a fact, a decision or a hypothesis. When all the statements of a section are of the same type, the mark may come only once, for the whole section. When the type is not clear, Claude asks, without hesitating. The texts for readers, such as the presentation, have no marks.
- Objectives are decisions. Claude suggests changing an objective only when it seems truly unviable. The author decides.
- The documentation records what is being done and why; it is not a diary.
- When a decision changes, rewrite or remove the text it replaces instead of adding to it.
- Markdown files: one line per paragraph or list item, never wrapped by hand.
