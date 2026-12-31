# Pluma

[Español](README.es.md) · [Open Pluma](https://yeehawadvisory.com/plumaplot/) · [How it works](how-it-works.md)

Pluma is a free illustrated guide to 150 birds of the Americas, with a private diary for the birds you see. You can use it in English or Spanish.

## What color is an Andean motmot?

Look at the blue on its crown. Follow the green down its back to the two blue paddles at the tip of its tail. How would you put those colors in order? And where would you put the red of its eye?

<picture>
  <source media="(max-width: 640px)" srcset="assets/compact-en.gif">
  <img src="assets/motmot-en.gif" alt="Andean motmot with seven colors from dark blue to pale gold, ordered from low to high. The red of the iris marks a single observation.">
</picture>

**[Open the Andean motmot in Pluma](https://yeehawadvisory.com/plumaplot/#FP076)** and compare the illustration with three photographs.

I saw a LinkedIn post about using the colors of fish to plot data. I wanted to try it with birds of the Americas. That’s how I started [PlumaPlot](https://github.com/yeehawadvisory/plumaplot), a Python library for people making charts.

I built Pluma so you could see the bird behind each scale. Under the motmot, the seven colors get lighter as the values rise. The red of the motmot’s eye is almost as dark as the second blue, so I kept it aside to highlight a point on a chart.

<p align="center">
  <a href="https://yeehawadvisory.com/plumaplot/#FP076"><img src="assets/pluma-en.png" width="286" alt="The Andean motmot in Pluma on a phone, with its scientific name, seven colors and field notes."></a>
</p>

## Who stopped by today?

[Bird of the Day](https://yeehawadvisory.com/plumaplot/) gives you a different bird each morning. When a bird lands outside your window, you can save the sighting before you know its name.

1. Open [My diary](https://yeehawadvisory.com/plumaplot/#diario). Take a photo or choose one from your phone.
2. Tap **Save to “My diary”**. You can leave the name blank. Your photo and notes stay on your device.
3. For help identifying the bird, tap **Send** to share a copy. Come back to **My sightings** in the same app for a reply. You decide whether to use the suggested name.

If we identify a species missing from the guide, your sighting can help me decide which bird to add next. Your photo stays private.

## How I built Pluma

How do you keep the colors in a Python notebook in sync with the ones someone sees on a phone? [See how the guide and the library share a catalog](how-it-works.md).

Created by **Federico Rubiano** · Published by [Yeehaw Advisory LLC](https://yeehawadvisory.com/)

The motmot illustration in the animation and screenshot is an AI adaptation of photographs by [Avargasc1](https://commons.wikimedia.org/wiki/File:Barranquero_Andino.jpg) and [Juan Camilo Losada Arias](https://commons.wikimedia.org/wiki/File:Barranuero_Momotus_aequatorialis_2019-04-16.jpg). The illustration is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
