# Ficha del Build con IA

## Equipo

Crudo

## Integrantes

- Dilan Joseph Sánchez Silva - CH-641

## App en PartyRock

[LLENAR: pegar aquí la URL pública después de publicar y compartir la app](https://partyrock.aws/u/DilanSanchez2004/O5_wGPnOnBid/Generador-de-Horarios-Universitarios-Inteligente)

## Problema

Muchos estudiantes universitarios pierden tiempo armando manualmente su horario de clases cada semestre: cruzan materias disponibles, secciones, horarios de profesores y sus propias preferencias de días libres o franjas horarias. Se complica más cuando tienen materias atrasadas de semestres anteriores que deben encajar sin chocar con las del semestre actual.

El resultado suele ser horarios mal planificados, con huecos innecesarios entre clases o cruces que se descubren tarde. Esta herramienta ayuda a cualquier estudiante que deba armar su horario a partir de la oferta de materias de su facultad, dándole combinaciones listas, sin cruces y ajustadas a sus preferencias.

## Cómo funciona

1. **Qué ingresa la persona:** su semestre actual, un archivo (CSV o TXT exportado desde Excel) con las materias disponibles del periodo, incluyendo las atrasadas marcadas como tal, y opcionalmente un día libre y una franja horaria preferida.
2. **Qué hace la IA:** al escribir "Generar" en el chat, analiza toda la información y arma las 3 mejores combinaciones de horario sin cruces. Si una materia atrasada tiene conflicto, lo señala en vez de ignorarlo.
3. **Qué resultado recibe:** 3 tablas tipo calendario semanal, con resumen de carga académica, horas muertas entre clases y una comparación final de las 3 opciones.
4. **Después:** puede pedir ajustes al chat (quitar una materia, cambiar de opción, plantear escenarios hipotéticos) y, si quiere, pegar el horario elegido en otro campo para generar una infografía visual tipo calendario con una imagen creada por IA.

## Prompts

### Widget: Calendario de Horario Sugerido

**Mensaje inicial del usuario:**

```text
Entendido, esperare. Cuando el estudiante escriba Generar o algo equivalente actua como un experto planificador academico universitario y haz lo siguiente con los datos ya compartidos arriba. Primero, si el texto pegado del Excel es demasiado ambiguo para identificar materia dia y horario, pide que lo aclaren en lugar de adivinar. Segundo, considera todas las materias del semestre actual mas las marcadas como atrasada junto al nombre como materias que deben intentar encajar en el horario. Tercero, genera combinaciones donde ninguna materia se cruce en dia y hora con otra. Cuarto, si una materia atrasada se cruza con una materia del semestre actual y no hay seccion alternativa, no la elimines en silencio, marca el conflicto claramente y explica el tradeoff. Quinto, intenta respetar el dia libre y la franja horaria preferida, pero si no es posible muestralas igual y aclara que la preferencia no se cumplio del todo. Sexto, presenta las 3 mejores combinaciones ordenadas de mejor a peor, cada una como una tabla semanal visual estilo calendario con los dias como columnas y las horas como filas, mostrando materia y seccion en cada celda. Septimo, para cada combinacion incluye un resumen breve de carga academica total en horas y creditos si estan disponibles, y un analisis de horas muertas entre clases por dia. Octavo, explica brevemente por que cada combinacion quedo en ese puesto. Noveno, al final agrega una tabla comparativa corta de las 3 opciones con columnas dias libres, horas muertas totales y cumplimiento de preferencias. Decimo, si hay materias atrasadas agrega un checklist educativo con los prerrequisitos tipicos de materias de ese nombre o nivel, aclarando que es orientativo y no una validacion oficial. Despues de la primera generacion, si el estudiante pide ajustes como quitar una materia, cambiar una seccion, elegir una opcion como definitiva, o plantea un escenario hipotetico tipo que pasa si repruebo tal materia, responde ajustando la tabla o explicando el impacto proyectado en su avance de forma educativa. Responde siempre en español de forma clara y organizada. Por ahora solo confirma brevemente que entendiste y espera la orden Generar.
```

**Mensaje inicial del asistente:**

```text
Hola, soy tu asistente de planificacion de horarios. Tengo acceso a tu semestre actual [Semestre Actual], el contenido que pegaste de tu Excel [Horarios Disponibles Excel], tu dia libre preferido [Dias Libres Preferidos] y tu franja horaria preferida [Preferencia de Franja Horaria]. No voy a generar nada todavia. Cuando quieras que arme tus horarios, simplemente escribe Generar.
```

### Widget: Infografia de Horario

**Descripción de imagen:**

```text
Infografia tipo calendario semanal universitario, limpia y moderna, mostrando el horario de clases descrito en [Horario Elegido Para Infografia], con los dias de la semana como columnas y bloques de color distintos para cada materia, estilo plano minimalista, colores pastel, tipografia clara y legible, diseño tipo app de productividad
```

## Cómo probarla

1. En **Semestre Actual** escribir: `5to semestre`
2. En **Horarios Disponibles Excel** subir un archivo CSV/TXT con este contenido:

   ```csv
   Calculo III, Seccion 1, Lunes, 08:00, 10:00
   Calculo III, Seccion 2, Miercoles, 10:00, 12:00
   Programacion II, Seccion 1, Martes, 08:00, 10:00
   Fisica II, Seccion 1, Lunes, 10:00, 12:00
   Calculo II (atrasada), Seccion 1, Lunes, 08:00, 10:00
   ```

3. Opcional: elegir **Viernes** como día libre preferido y **Mañana** como franja horaria preferida.
4. En el chat escribir: `Generar`
5. Opcional: pegar la combinación elegida en **Horario Elegido Para Infografia** para generar la imagen.

**Resultado esperado:** 3 combinaciones de horario sin cruces, cada una en tabla tipo calendario semanal, con resumen de carga académica, horas muertas, comparación final y, si aplica, alerta de conflicto con la materia atrasada.

## Capturas

![App en ejecución](capturas/demo.png)

LLENAR: subir las imágenes a `capturas/` (con datos de prueba) y ajustar las rutas.

## Siguiente paso

Agregar la opción de exportar el horario final elegido a un archivo de calendario (formato ICS) o a una tabla descargable, para que el estudiante no tenga que copiarlo manualmente a otra aplicación.