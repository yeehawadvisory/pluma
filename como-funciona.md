# Un ave, varios nombres

[Volver a Pluma](README.es.md) · [English](how-it-works.md)

En Colombia conocemos a esta ave como [barranquero andino](https://yeehawadvisory.com/plumaplot/#FP076). En inglés se llama *Andean Motmot*. Su nombre científico es *Momotus aequatorialis*. En Pluma y [PlumaPlot](https://github.com/yeehawadvisory/plumaplot) la encuentras con el mismo código, `FP076`.

## El barranquero en Python

[Explora la paleta](https://yeehawadvisory.github.io/plumaplot/#FP076) o usa el código, el nombre en español, el nombre en inglés o el nombre científico en Python.

```python
import plumaplot as pp

colores = pp.palette("FP076")
assert pp.palette("Barranquero andino") == colores
assert pp.palette("Andean Motmot") == colores
assert pp.palette("Momotus aequatorialis") == colores
print(*colores)
print(pp.accent("FP076"))
```

```text
#102E56 #055C92 #027B9E #079BAA #54B1A5 #81C69E #F2D798
#AC2234
```

Puedes escribir los nombres con o sin tildes y usar mayúsculas o minúsculas. Si solo recuerdas parte del nombre, `pp.search("motmot")` devuelve las coincidencias del catálogo. Puedes consultar los nombres que admite cada paleta con `pp.names("FP076")`.

## Por qué el rojo va aparte

Cuanto más alto es el valor, más claro es el color. En una escala de claridad de 0 para el negro a 100 para el blanco, el segundo azul mide **37**, el dorado pálido **87** y el rojo del iris **38**. Si pusiera el rojo después del dorado, el valor más alto se vería casi tan oscuro como el segundo más bajo.

Son valores redondeados de claridad CIELAB calculados a partir de los colores del gráfico. En [las mediciones publicadas para el barranquero](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/plumaplot/seven.csv#L77), cada paso fue más claro que el anterior tanto en la escala original como en [cinco simulaciones de diferencias en la visión del color](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/benchmarks/README.md).

## ¿Y si no sé cómo se llama el ave?

Guarda la foto en [Mi diario](https://yeehawadvisory.com/plumaplot/#diario). Si quieres ayuda, al tocar **Enviar** compartes una copia y, si lo deseas, la ciudad o la región donde la tomaste. Tus notas quedan en tu dispositivo. Pluma guarda un código privado para consultar la respuesta sin pedirte una cuenta ni un correo. Si borras los datos de la aplicación, puedes perder el diario y el código. Conserva las fotos originales.

Si identificamos una especie que falta en la guía, puedo contar las solicitudes sin incluir fotos ni ubicaciones en el catálogo. Cada ave de Pluma tiene siete colores. Solo incorporo una paleta a PlumaPlot si aporta una opción para hacer gráficos que la colección aún no ofrece.

Federico Rubiano · [Abrir Pluma](https://yeehawadvisory.com/plumaplot/)
