# One bird in two languages and a Python notebook

[Back to Pluma](README.md) · [Español](como-funciona.md)

Open [this page in Pluma](https://yeehawadvisory.com/plumaplot/#FP076) in English and you’ll see *Andean Motmot*. A friend who opens the same link in Spanish sees *Barranquero andino*. You both see the same illustration, scientific name and seven colors.

I wanted someone who liked those colors to be able to use them in a chart. Copying seven color codes by hand would work once. If I later corrected a color in the guide, I’d have to find every other place I had used it.

## Try the same bird in Python

The last part of the link, `FP076`, is the bird’s permanent catalog number. With [PlumaPlot 0.6.0 installed](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/README.md#install-with-conda), try the number and both names.

```python
import plumaplot as pp

colors = pp.palette("FP076")
es = "Barranquero andino"
en = "Andean Motmot"
assert pp.palette(es) == colors
assert pp.palette(en) == colors
print(*colors)
print(pp.accent("FP076"))
```

```text
#102E56 #055C92 #027B9E #079BAA #54B1A5 #81C69E #F2D798
#AC2234
```

The guide and the Python library take their colors from the same catalog. I checked all 150 birds in the guide against PlumaPlot 0.6.0 by catalog number. All 1,050 colors matched in order. That check also catches a swapped pair, which a simple count would miss.

## Why the red gets its own line

I arranged the seven colors so that higher values would look lighter.

On a lightness scale from 0 for black to 100 for white, the second blue measures **37**, the pale gold **87** and the red iris **38**. Put the red after the gold and the highest value suddenly looks about as dark as the second lowest. I use red to draw attention to a particular observation instead.

Those numbers are rounded CIELAB lightness values calculated from the chart colors. In [the published tests](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/plumaplot/seven.csv#L77), every step got lighter in the original colors and in [five simulations of color vision differences](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/benchmarks/README.md). The simulations can flag a reversal. Only a test with readers can tell us how well they read the chart.

## What happens when the bird is missing?

You can save an unidentified bird in [My diary](https://yeehawadvisory.com/plumaplot/#diario). If you ask for help, Pluma sends a copy of the photo and the city or region you choose to share. Your notes stay on your device. A private receipt lets the same app retrieve the reply without an account or email address. Keep the original photo. Clearing app data can erase the diary and the receipt.

If the species is missing from the guide, I can count requests for it without putting anyone’s photo or location in the catalog. Each new bird in Pluma gets seven colors. I consider a scale for PlumaPlot separately, based on what it adds to the choices people already have.

Do people have to know the exact name of something to find it in your catalog? [Tell me what they call it and where they get stuck.](https://yeehawadvisory.com/contact)

Federico Rubiano · [Open Pluma](https://yeehawadvisory.com/plumaplot/)
