# kindle-send

Una habilidad de [Claude Code](https://docs.anthropic.com/en/docs/claude-code) que convierte cualquier archivo markdown en un EPUB limpio con tono de artículo y lo envía por correo electrónico a la dirección de "Send-to-Kindle" de tu Kindle.

El flujo es sencillo: **markdown entrada → EPUB salida → correo a tu Kindle**. Lo interesante es lo que el orquestador (el agente de Claude Code que maneja la habilidad) puede añadir en cualquiera de los extremos:

- "Envía este archivo markdown a mi Kindle." → flujo directo.
- "Envía mi página de wiki de Obsidian sobre X a mi Kindle." → resuelve la página, aplica opcionalmente el preprocesador de Obsidian, opcionalmente hace una reescritura de tono y lo envía.
- "Compila un libro corto con estos cinco artículos y envíalo a mi Kindle." → obtiene cada artículo (herramientas web, RSS, etc.), los concatena como capítulos y lo envía.
- "Agrupa las publicaciones recientes sobre X en un solo EPUB." → el orquestador busca, elimina duplicados, compila y envía.

Los scripts principales solo se preocupan por: un archivo markdown, un título y un destino. Todo lo anterior —qué es el markdown, de dónde vino, cómo se ensambló— queda en manos del orquestador.

## Qué hacen los scripts

- **`scripts/kindle_book.sh`** — punto de entrada. Recibe un archivo markdown + título, construye un EPUB con la hoja de estilos de Kindle y lo entrega al backend de correo electrónico.
- **`scripts/build_epub.sh`** — envoltorio (wrapper) de pandoc. Markdown → EPUB3 con `kindle.css`. Ejecuta un pequeño pase de seguridad de sintaxis de Obsidian (wikilinks, incrustaciones de imágenes, callouts) para que pasar una página cruda de Obsidian no cause errores; sin embargo, el pase de seguridad es conservador y no dañará el markdown que no sea de Obsidian.
- **`scripts/send_email.py`** — backend de correo predeterminado. SMTP con credenciales desde variables de entorno. Intercambiable a través de `KINDLE_EMAIL_BACKEND`.
- **`scripts/kindle.css`** — hoja de estilos optimizada para Kindle. Fuerza el fondo blanco puro (el valor predeterminado `#fdfdfd` de pandoc se lee como un blanco roto visible en las pantallas eInk de Paperwhite), elimina los fondos de contenedor heredados y deja que el dispositivo elija la fuente.
- **`preprocessors/obsidian_clean.py`** — *opcional*. Si tu entrada es una página de vault al estilo Obsidian, esto elimina el frontmatter, descarta secciones de meta-wiki (Log, Schema, "What this X doesn't say"), convierte las citas `[[sources/<id>]]` en notas al pie numeradas (con una bibliografía generada extraída del frontmatter de cada página de origen) y aplana los wikilinks. No ejecutes esto en markdown que no sea de Obsidian, ya que espera las convenciones de Obsidian.
- **`references/rewrite_prompt.md`** — *opcional*. La plantilla de prompt para un pase de "reescritura de tono": transforma prosa de referencia densa y cargada de atribuciones en prosa periodística sin cambiar los hechos. Útil para entradas tipo vault o notas de investigación; innecesario para prosa que ya tenga formato de artículo.

## Prerrequisitos

- **Pandoc** ≥ 3.0. `apt install pandoc`, `brew install pandoc`, etc.
- **Python** 3.10+.
- **Una cuenta de correo que pueda enviar a tu Kindle.** El archivo `send_email.py` incluido usa SMTP estándar. Gmail con una [Contraseña de Aplicación](https://support.google.com/accounts/answer/185833) es el camino más fácil; cualquier servidor SMTP funciona.
- **Configuración de Send-to-Kindle en Amazon** (una sola vez):
  1. Inicia sesión en [Amazon Manage Your Content and Devices](https://www.amazon.com/hz/mycd/myx) → Preferences → Personal Document Settings.
  2. Anota tu **dirección de correo Send-to-Kindle** (ej. `tunombre_AbCdEf@kindle.com`) — esta será tu `KINDLE_EMAIL`.
  3. Agrega la **dirección de envío** (el usuario de SMTP) a la **Approved Personal Document E-mail List**. Sin esto, Amazon descartará todo silenciosamente.

## Configuración

| Variable               | Propósito                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------ |
| `KINDLE_EMAIL`         | Tu dirección de Send-to-Kindle.                                                         |
| `SMTP_HOST`            | ej. `smtp.gmail.com`.                                                               |
| `SMTP_PORT`            | `465` para SSL, `587` para STARTTLS.                                                   |
| `SMTP_USER`            | La dirección desde la que envías. Debe estar en la lista de remitentes aprobados de Amazon. |
| `SMTP_PASS`            | Contraseña de aplicación para `SMTP_USER`.                                                        |
| `SMTP_USE_SSL`         | Opcional. `1` para SSL, `0` para STARTTLS. Por defecto es SSL cuando el puerto es 465.           |
| `KINDLE_EMAIL_BACKEND` | Opcional. Ruta a un script de envío personalizado (ver "Intercambiar el backend de correo"). |

## Instalación

### Como habilidad de Claude Code

```bash
cd <tu-proyecto>/.claude/skills
git clone https://github.com/<owner>/kindle-send.git
chmod +x kindle-send/scripts/*.sh kindle-send/scripts/*.py kindle-send/preprocessors/*.py
```

Claude Code reconocerá la habilidad automáticamente. `SKILL.md` describe las frases activadoras ("send X to kindle", "compile X to kindle", "kindle this", etc.) y los pasos de orquestación.

### Independiente

Los scripts se pueden ejecutar de forma independiente; no se requiere Claude Code. Consulta "Uso manual" más abajo.

## Uso manual

El caso más sencillo: tienes un archivo markdown y quieres tenerlo en tu Kindle.

```bash
KINDLE_EMAIL="..." SMTP_HOST="..." SMTP_PORT="..." SMTP_USER="..." SMTP_PASS="..." \
    bash scripts/kindle_book.sh path/to/article.md "Título del Artículo"
```

Para páginas de vault al estilo Obsidian, ejecuta opcionalmente el preprocesador primero:

```bash
python3 preprocessors/obsidian_clean.py page.md "$VAULT_ROOT" cleaned.md
bash scripts/kindle_book.sh cleaned.md "Título de la Página"
```

Para un mini-libro de múltiples fuentes, simplemente concatena los capítulos markdown en un solo archivo y envíalo:

```bash
cat chapter1.md chapter2.md chapter3.md > book.md
bash scripts/kindle_book.sh book.md "Mi Libro Compilado"
```

Los saltos de capítulo de EPUB ocurren en cada H1 (según `kindle.css`), así que coloca cada capítulo bajo su propio `# Encabezado`.

## Reescritura de tono (opcional)

Si tu entrada es densa, cargada de atribuciones o tiene estilo de notas de investigación, es posible que desees un pase de tono antes de la construcción del EPUB. `references/rewrite_prompt.md` es una plantilla de prompt estrictamente limitada: preserva encabezados, notas al pie, tablas, listas, números, nombres y citas directas textualmente, mientras suaviza el andamiaje repetitivo hacia una prosa periodística.

Puedes manejar esto tú mismo con cualquier LLM que prefieras (Claude, GPT, modelo local). Al usar Claude Code, `SKILL.md` describe cómo el orquestador debe invocar a un subagente para este paso.

## Intercambiar el backend de correo

`kindle_book.sh` invoca a `KINDLE_EMAIL_BACKEND`, que por defecto es `scripts/send_email.py`. Cualquier ejecutable que acepte estas banderas funciona como reemplazo directo:

```
<tu-script> --to <addr> --subject <s> --body <b> --attach <file>
```

Casos de uso: relays SMTP corporativos, AWS SES, Mailgun, msmtp, mailx, clientes de Gmail basados en OAuth, etc.

## Estructura

```
kindle-send/
├── README.md
├── LICENSE
├── SKILL.md                          # instrucciones de orquestación para Claude Code
├── scripts/
│   ├── kindle_book.sh                # markdown + título -> EPUB -> correo
│   ├── build_epub.sh                 # envoltorio de pandoc
│   ├── send_email.py                 # backend SMTP predeterminado
│   └── kindle.css                    # hoja de estilos optimizada para Kindle
├── preprocessors/
│   └── obsidian_clean.py             # opcional, activable por el usuario
└── references/
    └── rewrite_prompt.md             # prompt opcional de reescritura de tono
```

## Licencia

MIT — ver [LICENSE](LICENSE).
