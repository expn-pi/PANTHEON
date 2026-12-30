# PANTHEON

**P**ortable **A**vatar **N**otation **T**ranslator **H**ub for **E**nvironments in **O**nline **N**etworks

PANTHEON is a system for creating and customizing avatars and humanoid characters in general. Each character is written in a portable notation, which any app, game or other digital environment can read and show in its own style.

<!-- Image: avatar customization (GIF), to be added at the end. -->

This repository presents the system and holds public information that other software can reference, such as the current [privacy policy](/Translators/AvatarBuilder/Privacy.md) of [PANTHEON Avatar Builder](https://play.google.com/store/apps/details?id=com.arm_i.pantheon) on Google Play.

## The notation

Instead of describing characters with graphics data, such as 3D meshes, voxels, 2D vectors or pixels, PANTHEON describes them by human traits: height, gender, body fat, muscles, facial features, hair size and curliness, skin and hair color, clothes, accessories and so on. The description is kept in a small text file with the `.pa` extension, for Portable Avatar. It is usually much smaller than any kind of graphics file, and easier to transfer, interpret and adapt across the most varied digital environments.

The notation is extensible: a character's description can hold traits that only some translators use. Even so, every translator still creates a character that matches all the other traits it knows. A helpful analogy is the way web browsers translate HTML files, which describe web pages: a page can hold tags that some browsers understand and others ignore, but every browser still builds the page from the parts it understands.

## The translators

A PANTHEON translator is any program that reads a `.pa` description and turns it into a character: a 3D model, a 2D drawing, or even a description in everyday language. Each translator has its own style, so the same character can, for example, look more realistic in one app and very cartoonish in another. This way, every character automatically fits the art direction of the virtual environment it is in.

## The hub

The hub is the online service where people keep their characters' descriptions, so that any translator can load them. The first hub is PANTHEON's own server, now in development. Its code will be public, along with a C# client for Unity that connects apps to it.

## Customization

In PANTHEON, every physical trait of a character is a value on a continuous scale, not an item picked from a list. Instead of settling for the closest option available, a person can adjust each trait until the character looks the way they want, and the clothes follow every change of the body, so they keep fitting the character.

The goal is to represent real human diversity, including both the extremes and some less common traits that can be essential to portray a character properly. Among many other traits, characters can be extremely short or tall, very thin or very heavy, with hair ranging from straight to very curly and skin ranging from the lightest to the darkest. Gender also varies continuously from feminine to masculine, and every new character starts in the middle of this scale, as neutral. This suits androgynous or genderless characters too, such as the angels and elves of fantasy literature.

In PANTHEON Avatar Builder, this is done by combining several techniques, such as blend shapes, bone transformations and texture interpolation. New transformation techniques are added whenever they prove better suited to new customizations that can represent the wide diversity of human beings.

## Origin

PANTHEON's principle goes back to 2004, when its author presented, as his undergraduate thesis, the program now called [PANTHEON Zep Tepi](https://github.com/expn-pi/PANTHEONZepTepi). Originally written in C, with OpenGL, it drew people in 2D from a text description of their traits. PANTHEON keeps the same idea: describe the person, and let each program show them in its own way.

## Current state

- **[PANTHEON Zep Tepi](https://github.com/expn-pi/PANTHEONZepTepi)**: the first translator of the PANTHEON system, created in 2004. It is an open source program where 2D characters are created, and it is being updated to the latest changes in the notation.
- **[PANTHEON Avatar Builder](https://play.google.com/store/apps/details?id=com.arm_i.pantheon)**: the first translator available to the public, free of charge. It is an app where 3D characters are created, and it can already be downloaded for Android on Google Play.
- **PANTHEON server**: the first hub, online and in development.
- **PANTHEON client**: a Unity package that will connect apps made with Unity to the hub. It is also in development.

The repositories of the server and the client will be linked here as soon as they are public.

## What's next

- **Remaking PANTHEON Zep Tepi to run in web browsers**, so that anyone can try a PANTHEON translator without installing anything.
- **Connecting PANTHEON Avatar Builder to the hub**, so that people can keep their characters online and take them to other apps.
- **PANTHEON Moai**, a new app with a stylized look, very different from PANTHEON Avatar Builder's. It will read the same descriptions, showing how the same character adapts to the art direction of each app.
- **Publishing the notation's specification**, so that anyone can write their own translators.
