# Mis pendientes — plantilla para Claude

Plantilla HTML gratuita para armar tu propio tablero personal de pendientes dentro de Claude, sin programar. Un recurso de **No me vendas humo**.

## Descarga la plantilla

👉 [Descargar `mis-pendientes.html`](https://github.com/danielherrodri/mis-pendientes-claude/blob/main/mis-pendientes.html)

En esa página, usa el botón de descarga (el ícono ⬇ «Download raw file») arriba a la derecha del archivo. También puedes abrir el [archivo directo](https://raw.githubusercontent.com/danielherrodri/mis-pendientes-claude/main/mis-pendientes.html) y elegir clic derecho → **Guardar como...**

## Cómo armar tu tablero en 3 pasos

1. **Descarga** la plantilla `mis-pendientes.html` con el enlace de arriba.
2. **Abre un chat nuevo en Claude** y adjunta el archivo `mis-pendientes.html`.
3. **Pega el prompt completo** de abajo, envíalo, responde las 6 preguntas que te hará Claude y prueba agregar un pendiente y recargar la página para confirmar que se guardó bien.

## El prompt (cópialo completo)

```
Quiero mi propio tablero personal de pendientes. Te adjunto una plantilla HTML que ya funciona. Háblame en español, claro y breve. No soy una persona técnica.

1. PREGÚNTAME PRIMERO
Hazme estas preguntas juntas y espera mis respuestas:
- ¿Cuáles son mis áreas? De 1 a 5, por ejemplo: Trabajo, Finanzas, Casa.
- ¿A qué me dedico y qué tareas repito cada semana o cada mes?
- ¿Qué me gustaría aprender? De 1 a 4 temas.
- ¿Quiero un versículo diario? ¿Quiero registrar mi ciclo menstrual?
- ¿En qué país vivo?
- ¿Qué pendientes tengo hoy y cuándo vencen?

2. CONFIGURA LA PLANTILLA
- Lee el archivo completo antes de usarlo.
- Cambia solo el bloque CONFIG: áreas, versículo, ciclo, ayuda, rutas y rutinas. No reescribas ni rediseñes lo demás.
- Escribe una ruta de 5 pasos por cada tema que quiero aprender, con ejercicios de mi trabajo o mi vida.
- Escribe de 3 a 5 rutinas según lo que repito. Di con honestidad qué puedes hacer tú y qué me toca a mí. Los pagos, las firmas y los trámites oficiales siempre me tocan a mí.
- Busca en una fuente oficial la línea de apoyo emocional y el número de emergencias de mi país.

3. CREA EL ARTEFACTO
- Créalo como artefacto privado llamado "Mis pendientes", a partir de ese archivo.
- Declara la capacidad de base de datos (db), con lectura y escritura solo para mí (owner). Sin eso no se guarda nada.
- Declara también la capacidad desktop, si está disponible, para poder instalarlo.
- Si en mi cuenta no puedes crear artefactos que guarden datos, dímelo antes de seguir.

4. CARGA MIS PENDIENTES
Guárdalos en la colección "tareas", un documento por pendiente, con estos campos:
t (qué hacer, empieza con verbo), a (área: a1 a a5, en el orden de CONFIG), f (fecha AAAA-MM-DD o null), st ("pendiente", "revisar", "hecho" o "descartado"), h (fecha en que se hizo o null), nota, fn (aclaración de la fecha o null), pasos (lista de {t, d}), src ({n, u} o null), creada (fecha ISO), ia ({q: "claude", "duet", "code" o "tu"; h: qué puede adelantar; tu: qué me toca; p: indicación para copiar}).
- Usa "pendiente" solo para lo que yo te diga. Lo que tú encuentres o supongas va en "revisar".
- No inventes fechas ni datos.
- Mis documentos van en la colección "biblioteca": n (nombre), u (enlace https), a (área), k ("Documento", "Hoja", "Presentación" o "Enlace"), d (fecha), fijo (false).

5. CREA UNA SKILL "actualizar-pendientes"
Que se active con "actualiza mis pendientes" y haga esto:
- Pedirme permiso antes de leer mi correo, archivos o chats.
- Leer las reglas activas de la colección "reglas" y aplicarlas.
- Comparar con lo que ya existe para no duplicar.
- Enseñarme lo nuevo y guardar solo lo que yo apruebe.
- No leer las colecciones "animo", "ciclo" ni "personal", porque son privadas.

6. REVISA Y EXPLÍCAME
- Confirma que mis pendientes quedaron guardados.
- Pídeme que agregue uno, recargue la página y te diga si sigue ahí.
- Dime en 5 pasos cómo usarlo cada mañana y cómo fijarlo en mi barra lateral.
```

---

¿Te sirvió? Cuéntanos en [@nomevendashumo_](https://x.com/nomevendashumo_).
