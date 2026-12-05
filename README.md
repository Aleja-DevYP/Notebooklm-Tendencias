# StudyMate AI — Interfaz de estudio

Interfaz de un asistente de estudio que responde preguntas sobre tus apuntes y **cita la fuente** de cada afirmación. Sidebar de materias, conversación con referencias numeradas, bloques de código y un composer tipo command bar.

![Interfaz de StudyMate AI](docs/studymate.png)

---

## Mi rol

Trabajé en la **capa de interfaz**, en equipo:

- **Sistema visual**: tipografía, color, espaciado, radios y estados.
- **Componentes**: burbujas de chat, tarjeta de respuesta con citas `[1]`, `[2]`, badges de contexto y bloques de código.
- **Layout de tres zonas**: navegación de materias, hilo de conversación y composer fijo.
- **Detalle de lectura**: jerarquía dentro de una respuesta larga —lista numerada, ejemplo práctico y fórmula en monoespaciado.

> Este repositorio contiene la interfaz que construí. La recuperación de documentos y la generación de respuestas son trabajo del resto del equipo y no se publican aquí.

---

## Qué muestra la pantalla

| Zona | Contenido |
| --- | --- |
| **Sidebar** | Materias del curso, con la activa resaltada |
| **Header** | Estado del asistente y avatar |
| **Conversación** | Pregunta del usuario y respuesta con referencias numeradas |
| **Composer** | Input tipo command bar, con adjuntar fuente y enviar |

- Las citas `[1]`, `[2]`, `[3]` van en línea con el texto, en un tamaño menor, para no romper la lectura.
- El bloque de ejemplo usa monoespaciado y alineación por columnas para que la aritmética se lea de un vistazo.
- El layout ocupa el alto completo de la ventana y sólo hace scroll el hilo de conversación.

---

## Stack

`Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS 4` · `lucide-react`

---

## Correrlo en local

Requiere Node 20+.

```bash
npm install
npm run dev
```

Abre `http://localhost:3000`.

---

## Autor

**Carlos Zorrilla** — [GitHub](https://github.com/Aleja-DevYP) · [Portafolio](https://aleja-devyp.github.io)
