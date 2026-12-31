# El barranquero andino en dos idiomas

[Volver a Pluma](README.es.md) · [English](how-it-works.md)

La [misma ficha de Pluma](https://yeehawadvisory.com/plumaplot/#FP076) dice *Barranquero andino* en español y *Andean Motmot* en inglés. En ambos idiomas el enlace termina en `FP076`. Es el número que identifica a *Momotus aequatorialis* en el catálogo y se conserva aunque cambie el nombre.

Quería que, si te gustaban los colores de la guía, pudieras usarlos en un gráfico. Si guardaba otra copia en Python, tendría que hacer cada corrección dos veces. Por eso la guía y [PlumaPlot](https://github.com/yeehawadvisory/plumaplot) toman los colores de un mismo catálogo.

## El barranquero en Python

Con PlumaPlot instalado, puedes buscar el ave por cualquiera de los dos nombres y obtener los mismos siete colores que con `FP076`.

```python
import plumaplot as pp

colores = pp.palette("FP076")
assert pp.palette("Barranquero andino") == colores
assert pp.palette("Andean Motmot") == colores
print(*colores)
print(pp.accent("FP076"))
```

```text
#102E56 #055C92 #027B9E #079BAA #54B1A5 #81C69E #F2D798
#AC2234
```

Comparé las 150 aves de Pluma con las de PlumaPlot 0.6.0 por su número de catálogo. Los 1.050 colores coincidieron en el mismo orden.

## Por qué el rojo va aparte

Cuanto más alto es el valor, más claro es el color. En una escala de claridad de 0 para el negro a 100 para el blanco, el segundo azul mide **37**, el dorado pálido **87** y el rojo del iris **38**. Si pusiera el rojo después del dorado, el valor más alto se vería casi tan oscuro como el segundo más bajo.

Son valores redondeados de claridad CIELAB calculados a partir de los colores del gráfico. En [las mediciones publicadas para el barranquero](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/plumaplot/seven.csv#L77), cada paso fue más claro que el anterior tanto en la escala original como en [cinco simulaciones de diferencias en la visión del color](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/benchmarks/README.md). Para saber con qué precisión se interpreta el gráfico, habría que probarlo con lectores.

## ¿Y si no sé cómo se llama el ave?

Guarda la foto en [Mi diario](https://yeehawadvisory.com/plumaplot/#diario). Si quieres ayuda, al tocar **Enviar** compartes una copia y, si lo deseas, la ciudad o la región donde la tomaste. Tus notas quedan en tu dispositivo. Pluma guarda un código privado para consultar la respuesta sin pedirte una cuenta ni un correo. Si borras los datos de la aplicación, puedes perder el diario y el código. Conserva las fotos originales.

Si identificamos una especie que falta en la guía, puedo contar las solicitudes sin incluir fotos ni ubicaciones en el catálogo. Cada ave de Pluma tiene siete colores. Solo incorporo una paleta a PlumaPlot si aporta una opción para hacer gráficos que la colección aún no ofrece.

Si tus clientes usan un nombre y tu catálogo usa otro para el mismo producto, [cuéntame un caso](https://yeehawadvisory.com/contact).

Federico Rubiano · [Abrir Pluma](https://yeehawadvisory.com/plumaplot/)
