# Planos Cuadrante

Pequeña aplicación web (un solo archivo, sin instalación) para:

1. Importar un plano en PDF y elegir la página.
2. Definir la escala marcando dos puntos de una medida conocida (o indicando la escala nominal, p. ej. 1:100).
3. Colocar sobre el plano rectángulos, círculos y líneas con las medidas reales que indiques (m, cm o mm).
4. Medir distancias, mover/editar/borrar figuras y exportar el resultado a PNG o guardar el proyecto en JSON.

## Cómo abrir

Versión publicada: <https://alexgue.github.io/miniapps-floor-plan-tools/>

En local, haz doble clic en `index.html` (se abre en el navegador). Necesita conexión a internet para descargar la librería pdf.js desde CDN.

Si tu navegador bloquea la carga del PDF al abrir el archivo directamente, sírvelo en local desde la carpeta del proyecto:

```bash
python3 -m http.server 8765
```

y abre <http://localhost:8765>.

Los planos que cargues no se suben a ningún sitio: se leen en tu navegador.

## Uso

1. **Plano PDF**: selecciona el archivo o arrástralo al área de dibujo. Puedes probar con `ejemplo_plano_prueba.pdf` (su cota mide 5,00 m).
2. **Página**: haz clic en la miniatura de la página que quieras.
3. **Escala**: pulsa «Marcar 2 puntos…», haz clic en los dos extremos de una cota o pared conocida, escribe la distancia real y «Aplicar».
   Alternativa: escribe el denominador de la escala nominal (100 para 1:100). Esto asume que el PDF está a tamaño de papel real.
4. **Figuras**: elige tipo, medidas, rotación, color y nombre; pulsa «Colocar en el plano» y haz clic donde quieras el centro.
   Para líneas: primer clic = inicio, mueve el ratón para orientar, segundo clic fija la dirección (Mayús = ángulos de 15°).
   Con una figura seleccionada puedes cambiar sus valores y pulsar «Aplicar a la selección», o arrastrarla para moverla.
5. **Guardar / exportar**: PNG con el plano y las figuras, o JSON del proyecto (se puede volver a cargar sobre el mismo PDF).
   El trabajo también se guarda automáticamente en el navegador y se ofrece restaurarlo al volver a abrir el mismo PDF.

Atajos: rueda = zoom · arrastrar el fondo = desplazar · `Esc` cancelar · `Supr` borrar selección · `0` ajustar vista · `M` medir · `V` seleccionar.
