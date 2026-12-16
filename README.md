# dish-untargeted-contamination-diagnosis
Metabolómica no dirigida LC-Orbitrap en cuatro grupos de DISH, con xcms en R. Acabó en una contaminación por PEG.

Cuatro grupos de pacientes: fast-ossifier, low-load DISH, vascular DISH y non-DISH. Se buscaban diferencias entre ellos. Orbitrap Exploris 120, positivo y negativo.

Se pasaron 40 muestras y más tarde otras 31, siempre en orden aleatorio y con QC-pool, blancos y blancos de extracción.

En la primera tanda salían 21 features entre 2 y 4 veces más altas en fast-ossifier y low-load que en los otros dos grupos. Pintaba bien, pero al mirar cómo rompían no me convencían: varias eran series multicargadas, alguna con 26 iones agrupados. Lo dejamos en pausa hasta ver la segunda tanda.

En la segunda el PCA separa dos bloques en el PC1 (28,3%) que no tienen nada que ver con el grupo clínico. Las que se apartan son 10 de las 31: de la M01 a la M05, la M24 y de la M28 a la M31. Es decir, las primeras y las últimas contra el resto. En los espectros se ve la escalera de 44,026 Da, es decir, PEG.

Para saber de dónde venía se fue descartando:
- el equipo no es, el orden era aleatorio y el RSD del TIC en QC es de 0,9% en positivo y 1,2% en negativo
- la extracción tampoco, en los blancos de extracción no aparecen esos picos
- reextracción de nueve de esas diez (todas menos la M28, no se pudo por falta de volumen) y vuelven a caer en el mismo bloque

Solo queda que venga de antes, de la recogida o el almacenaje. Falta trazabilidad de las muestras y eso no se arregla procesando.

Visualmente las diferencias se ven, en los EIC los dos bloques no se parecen. Para mejorar, lo siguiente sería romper los metabolitos que quedaron significativos, por ejemplo por infusión directa a varias energías de colisión. Cuesta poco y mejoraría mucho la anotación.

Próximos pasos: pedir lote de tubos y condiciones de almacenaje de cada muestra, y meter un blanco de tubo.
