# brito-bot 🤖

Herramienta gratis para **@brito.com.ar** que reemplaza ManyChat y Metricool:

1. **Responde en público los comentarios** de los reels que vos elijas (lo que ManyChat Free dejó de hacer después de los 25 contactos por mes).
2. **Publica reels en Instagram**, ya o **programados para una hora**, sin el límite de 20 posteos por mes de Metricool.
3. **Cuenta los votos A/B** de las series (DECIDÍ VOS, ¿QUÉ HARÍAS?) y guarda quién ganó.
4. **Te manda un informe por mail cada lunes** con las vistas, el alcance, los compartidos y los guardados de cada reel.
5. **Responde en público los comentarios de la página de Facebook «Brito»** y **sube los reels también ahí**.
6. **Te avisa de posibles clientes**: si alguien comenta «precio», «info», «me interesa»…, le responde «¡Te escribo por privado!» y te llega un mail para que le escribas vos.
7. **Programa carruseles e historias**, no solo reels.

Reglas que el bot cumple siempre:

- Responde **solo en público**, debajo del comentario. **Nunca manda mensajes directos**: los DM los seguís contestando vos.
- **Nunca responde dos veces el mismo comentario.** Lleva un registro (`estado/respondidos.json`) y, además, si ve que la cuenta ya respondió ese comentario (aunque lo hayas hecho vos a mano), lo saltea.
- Solo toca los reels que estén anotados en `config/reels.json`.
- Como mucho manda 30 respuestas cada vez que corre, con una pausa de unos segundos entre una y otra, para que Instagram no lo tome como spam.

---

## Dónde corre y por qué

> GitHub no respeta el "cada 5 minutos": arranca el bot más o menos una vez por hora. Por eso, cada vez que arranca, el bot se queda trabajando ~55 minutos y da una vuelta cada 5 minutos (`ciclo.mjs`).


Corre en **GitHub Actions**, en el repositorio público [`brito-coder/brito-bot`](https://github.com/brito-coder/brito-bot).

- **Es gratis y sin tope**: en los repositorios públicos, GitHub no cobra los minutos.
- **Funciona con la Mac apagada.** Lo descartado: un programa en la Mac (launchd) solo anda con la compu prendida y despierta. Los capítulos salen a las 21 h, justo cuando más comentarios entran.
- **No pone en riesgo tu web.** Lo descartado: Netlify. Con el plan gratis, si se gastan los créditos del mes, Netlify **pausa todos tus sitios**, incluido britoredes.netlify.app. Además, tu web hoy se sube arrastrando la carpeta, y las funciones programadas necesitan otra forma de subirla.
- **Está todo a la vista**: los códigos, las frases y el registro se ven en GitHub. El token **no** se ve: se guarda como "secret" y nadie lo puede leer, ni siquiera vos desde la web.

Lo único malo es que GitHub no es exacto con el reloj. Pide correr cada 5 minutos, pero cuando hay mucha gente usándolo se puede atrasar y pasar a cada 10 o 15 minutos. Para responder votos alcanza y sobra.

> Que el repositorio sea público no expone nada privado. Ahí se ven el código, las frases (que igual se publican en Instagram) y los números de los comentarios ya respondidos, sin nombres de usuario.

---

## Cómo agregar un reel para que el bot lo responda

1. Entrá a [`config/reels.json`](https://github.com/brito-coder/brito-bot/blob/main/config/reels.json) en GitHub y tocá el lápiz ✏️ (Edit). Se puede hacer desde el celular.
2. Dentro de `"reels": [ ... ]`, agregá un bloque así:

```json
{
  "nombre": "DECIDÍ VOS cap 2",
  "link": "https://www.instagram.com/reel/XXXXXXXXX/",
  "activo": true,
  "frases": [
    "¡Voto contado! 🗳️ El viernes a las 21 h se ve qué pasa.",
    "Anotado 👀 Seguí la cuenta para ver cómo termina.",
    "¡Ese voto suma! 🔥"
  ]
}
```

3. Tocá **Commit changes**. En la próxima vuelta (unos 5 minutos) el bot ya empieza a responder.

Para tener en cuenta:

- **El link** es el del reel. Lo sacás con *Compartir → Copiar enlace*.
- **Las frases** se van turnando: la primera respuesta usa la frase 1, la segunda la frase 2, y así, y cuando se terminan vuelve a empezar. Poné por lo menos 3 o 4 frases distintas, así no queda todo igual (Instagram castiga las respuestas repetidas).
- **`{usuario}`** dentro de una frase se cambia por el @ de la persona. Por ejemplo, `"¡Gracias {usuario}!"` se publica como `¡Gracias @juan!`.
- **Si hay más de un reel**, separá cada bloque con una coma `,`. Si te olvidás de la coma, el bot no arranca. Si pasa eso, avisale a Claude.
- **Para frenar un reel** sin borrarlo, cambiá `"activo": true` por `"activo": false`.

Opciones extra, para poner dentro del bloque si las necesitás:

- `"solo_si_contiene": ["A", "B"]`: responde solo los comentarios que digan alguna de esas palabras.
- `"solo_desde": "2026-11-11T00:00:00"`: ignora los comentarios anteriores a esa fecha. Sirve para no responder los viejos de un reel que ya tiene muchos.

---

## Cómo publicar un reel

**Desde el celular o la web (sin la Mac):**

1. Entrá a [Actions → Publicar reel](https://github.com/brito-coder/brito-bot/actions/workflows/publicar.yml) y tocá **Run workflow**.
2. Completá los datos:
   - **video**: un link público que termine en `.mp4`.
   - **caption**: el texto del reel.
   - **bot** (opcional): un nombre para el reel. Si lo ponés, el bot empieza a responder sus comentarios con las frases por defecto.
3. Tocá **Run workflow**. En 1 a 3 minutos el reel queda publicado.

**Desde la Mac, con un archivo** (normalmente lo hace Claude):

```bash
node publicar.mjs --archivo ~/Desktop/reel.mp4 --caption-archivo caption.txt --bot "DECIDÍ VOS cap 2"
```

Esto sube el video a la página pública del repositorio (GitHub Pages), espera a que Instagram lo procese y lo publica. Si le agregás `--prueba`, hace todo menos el último paso: sirve para chequear que el video anda sin publicar nada.

Para tener en cuenta:

- Instagram pide videos **MP4 verticales 9:16**, de 3 segundos a 15 minutos, de menos de 300 MB.
- Se pueden publicar hasta **50 posteos por día** por la API.
- **Las frases por defecto** (`frases_por_defecto` en `config/reels.json`) son las que usa el bot cuando agregás un reel desde acá. Cambialas cuando quieras.

---

## Votos

Cada ~5 minutos el bot cuenta los votos de los reels que tienen `"votacion": ["A", "B"]` en `config/reels.json`. El resultado queda en [`estado/votos.json`](estado/votos.json).

- Cuenta **un voto por persona**: si alguien cambia de opinión, vale el último.
- Entiende «A», «la b», «Opción B», «El A y lo denuncio»…
- Si un comentario no se entiende, o nombra las dos opciones, no lo cuenta.

Para verlo al instante desde la Mac:

```bash
node votos.mjs
```

## Reels programados (reemplaza a Metricool)

```bash
node programar.mjs --archivo reel.mp4 --caption-archivo caption.txt --cuando "2026-11-12 21:00" --bot "DECIDÍ VOS cap 2" --votacion --anterior "DECIDÍ VOS cap 1"
```

El video queda en la cola (`docs/cola/`) y GitHub lo publica solo a esa hora de Mendoza, aunque la Mac esté apagada. GitHub se puede atrasar de 5 a 15 minutos. Cuando sale:

- Con `--bot`, el bot empieza a responder sus comentarios.
- Con `--votacion`, cuenta sus votos.
- Con `--anterior`, el capítulo anterior pasa a responder «ya salió el capítulo siguiente».

Otros comandos útiles:

- `node programar.mjs --lista`: muestra qué hay en la cola.
- `node programar.mjs --cancelar <carpeta>`: lo saca de la cola, si todavía no salió.

### Carruseles e historias

```bash
node programar.mjs --carrusel carpeta/de/slides --caption-archivo caption.txt --cuando "2026-11-12 13:00"
node programar.mjs --historia historia.png --cuando "2026-11-12 20:55"
```

- **Carrusel:** de 2 a 10 slides (MP4, JPG o PNG), en orden alfabético. Si en la carpeta hay archivos `slide-*`, usa solo esos y deja afuera `hoja.png`, `miniatura.png`, etc.
- **Historias:** van en vertical 9:16.
- **PNG:** se pasan solos a JPG, que es lo que pide Instagram.

### Reels en Facebook

Con `"publicar_reels": true` en el bloque `facebook` de `config/reels.json`, cada reel programado se sube además como reel a la página «Brito». Si no querés que uno vaya a Facebook, agregá `--sin-facebook`.

## Aviso de posibles clientes

Mira los comentarios de los últimos 12 posts buscando las palabras de `"clientes" → "palabras"` en `config/reels.json`: precio, info, me interesa, presupuesto… También busca la `"palabra_clave"` de cada reel, por ejemplo `"palabra_clave": "ABIERTO"` en un reel de venta.

Cuando encuentra una:

1. Le responde en público una de las frases de `"clientes" → "frases"`, del estilo «¡Te escribo por privado! 📩».
2. Te llega un **mail de GitHub** con el @, el comentario y el link.
3. **El privado lo mandás vos.** El bot nunca manda mensajes directos.

## Informe semanal

Todos los lunes a las 9 (hora de Mendoza) GitHub arma el informe y te lo manda por mail. Llega como un "issue" del repositorio. También queda guardado en la carpeta [`informes/`](informes/).

Para sacarlo cuando quieras:

```bash
node metricas.mjs
```

## Facebook

En `config/reels.json`, el bloque `"facebook"` maneja las respuestas en la página «Brito»:

- `activo`: prende o apaga las respuestas en Facebook.
- `dias`: cuántos días para atrás mira (posts y reels de la página).
- `frases`: las frases que usa para responder.

Igual que en Instagram, responde **solo en público** y nunca dos veces el mismo comentario.

## Si algo deja de andar

- **Ver qué hizo el bot:** entrá a [Actions](https://github.com/brito-coder/brito-bot/actions). Cada vuelta muestra qué comentarios respondió.
- **Error "token" o "session has been invalidated":** pasa si cambiaste la contraseña de Facebook o le sacaste permisos a la app. Hay que sacar un token nuevo (ver [`CONFIGURAR-META.md`](CONFIGURAR-META.md)) y correr `node configurar.mjs`.
- **Probar sin publicar nada:** corré `node comentarios.mjs --prueba`. Muestra qué respondería, sin mandar nada.
- **Si GitHub deja de correr el bot:** GitHub apaga las tareas programadas de un repositorio que pasa 60 días sin cambios. El bot guarda su registro seguido, así que no debería pasar. Si igual pasa, entrá a Actions y tocá **Enable workflow**.

## Archivos

| Archivo | Para qué es |
| --- | --- |
| `config/reels.json` | Los reels que responde el bot y sus frases. **Es el único que vas a tocar.** |
| `comentarios.mjs` | El que responde los comentarios. |
| `publicar.mjs` | Publica un reel ya. |
| `programar.mjs` / `cola.mjs` | Deja reels programados / los publica a la hora. |
| `votos.mjs` | Cuenta los votos A/B. |
| `metricas.mjs` | Arma el informe de métricas. |
| `facebook.mjs` | Responde comentarios en la página de Facebook. |
| `clientes.mjs` | Aviso de posibles clientes. |
| `ciclo.mjs` | La vuelta completa del bot cada 5 minutos. |
| `configurar.mjs` | Guarda el token. Se usa una sola vez. |
| `estado/` | El registro de lo que ya se respondió. No lo toques. |
| `CONFIGURAR-META.md` | Paso a paso para crear la app de Meta y sacar el token. |
