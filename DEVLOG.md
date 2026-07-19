# DEVLOG — Base de datos de proyectos Coordina BIM Consulting

Registro de la migración desde Excel a Airtable y la conexión con la página web (Claude Design). Última actualización: 2026-07-13.

---

## 1. Objetivo del proyecto

Crear una base de datos única de proyectos (portafolio de la oficina) que:
- Reemplace el Excel disperso como fuente de verdad.
- Permita filtrar/navegar proyectos fácilmente.
- Aloje imágenes de cada proyecto.
- Alimente automáticamente el portafolio de la página web (Claude Design) vía API.

**Arquitectura elegida:** Airtable = fuente de datos y fotos → API REST → Web (Claude Design) consume solo lo publicado.

---

## 2. Airtable — datos de acceso

- **Base:** `Proyectos Coordina`
- **Base ID:** `appcfnhyOaMOMJjsc`
- **Tabla:** `Proyectos` (ID: `tblCZ3jUhz5jjLoYE`)
- **Cuenta dueña de la base:** `coordinabimconsulting@gmail.com`
- **Token API:** generado por el usuario (`pat...`), guardado por el usuario en variable de entorno `AIRTABLE_TOKEN` del lado de Design. **No está guardado en este archivo ni en el repo por seguridad.**

### Estructura de campos

| Campo | Tipo | Notas |
|---|---|---|
| `ID` | Texto de línea única | Permanente, formato `P001`...`P080`. Nunca se recalcula. Es la llave estable para carpetas de imágenes. |
| `Código` | Texto de línea única | Código tipológico (ej. `SAL-01`), heredado del Excel original. |
| `Proyecto` | Texto de línea única | Nombre del proyecto. |
| `Tipología` | Selección única | Categoría (Salud, Oficinas, Retail, etc.). |
| `Servicios` | Selección múltiple | Coordinación BIM, Modelación de especialidades, BIM Management, Asesoría BIM, Asesoría en Obra, Modelado As-Built, Escaneo láser 3D. |
| `Descripción` | Texto largo | Descripción del servicio prestado. |
| `Cliente` | Texto de línea única | |
| `Año` | Selección única | Año o rango de años. |
| `Superficie (m2)` | Número | |
| `Tiene imágenes` | Casilla | Se activa cuando el campo `Archivos adjuntos` tiene contenido. |
| `Publicado` | Casilla | **Controla qué sale en la web.** Solo se activa manualmente cuando el proyecto tiene fotos reales y se quiere publicar. |
| `Destacado` | Casilla | Para elegir portada/orden en el portafolio (uso futuro). |
| `Estado` | Selección única | En diseño, En construcción, Terminado, Concurso. |
| `Archivos adjuntos` | Adjuntos | Imágenes del proyecto, alojadas por Airtable. |

### Automatización configurada

- **Trigger:** cuando `Archivos adjuntos` deja de estar vacío (transición, no estado continuo).
- **Acción:** marca `Tiene imágenes` = ✓.
- `Publicado` se dejó **fuera de la automatización a propósito** — es una decisión editorial manual del usuario, no debe activarse solo.

---

## 3. Decisiones clave y su razón

- **Por qué Airtable y no seguir en Excel:** Excel no aloja imágenes de forma nativa; Airtable sí, y además ofrece vistas tipo galería, filtros y una API limpia para conectar con la web.
- **Por qué un `ID` de texto fijo y no un Autonumber:** se decidió mantenerlo como texto de línea única con valores ya asignados (`P001`...), es igual de estable siempre que no se edite a mano.
- **`Publicado` ≠ `Tiene imágenes` automatizado:** para no perder control editorial sobre qué se muestra al público, aunque el proyecto ya tenga fotos.
- **Proyectos con nombre duplicado resueltos:**
  - `CUL-02` ("Cenro Antártico Internacional", con typo) y `CUL-07`/P025 ("Centro Antártico Internacional") son proyectos **distintos**: `CUL-02` es la actualización de diseño 2025, `CUL-07` es el proyecto original 2018/2019. Se corrigió el nombre de `CUL-02` a "Centro Antártico Internacional, Actualización Diseño".
  - `VIV-11` ("Edificio Génesis", residencial, BAU Ingenieros Consultores, 2014) y `OFI-11` ("Edificio Génesis", oficinas, mismo cliente, sin año) son proyectos **distintos** a pesar del nombre y cliente idénticos — uno es vivienda, el otro oficinas. Se creó `OFI-11` como proyecto nuevo tras descartar inicialmente por error de duplicado.
  - `VIV-16` (Excel) se descartó por ser un duplicado real de `VIV-11`.

---

## 4. Proyectos nuevos agregados durante la sesión (no estaban en el Excel original de 75 filas)

| ID | Código | Proyecto | Cliente | Origen |
|---|---|---|---|---|
| P076 | RET-09 | Local Swarosky Terminal Nacional Aeropuerto de Santiago | Starbucks | Agregado desde Excel actualizado |
| P077 | EDU-05 | Alianza Francesa | Alianza Francesa | Agregado desde Excel actualizado |
| P078 | IND-02 | Bodegas Sky Airlines | Sky Airlines | Agregado desde Excel actualizado |
| P079 | OFI-11 | Edificio Génesis | BAU Ingenieros Consultores | Agregado desde Excel actualizado (ver nota duplicados arriba) |
| P080 | RET-10 | Local CAVA Aeropuerto NPU | FS Arquitectos | Agregado desde Excel actualizado |

Total actual de la base: **80 proyectos**.

---

## 5. Migración de imágenes

### Fuente de las imágenes
Carpeta de Google Drive **"Carpeta Imagenes Cowork"**, propiedad de `coordinabimconsulting@gmail.com`, organizada en 10 subcarpetas por tipología (`CUL-CULTURA`, `DEP-DEPORTIVO`, `EDU-EDUCACIONAL`, `HOT-HOTEL`, `IND-INDUSTRIAL`, `INF-INFRAESTRUCTURA`, `OFI-OFICINAS`, `RET-RETAIL`, `SAL-SALUD`, `VIV-EDIFICIO VIVIENDA`), y dentro de cada una, una carpeta por proyecto (`CÓDIGO Nombre`).

Ruta local equivalente (sincronizada vía OneDrive):
`F:\Carpetas Ondrive\Coordina\OneDrive\OneDrive - Coordina BIM Consulting\Coordina\Data de Proyectos\00 Imagenes Oficiales Proyectos`

### Método usado para subir a Airtable
1. La carpeta debe compartirse **directamente con la cuenta específica** del usuario (no solo "cualquiera con el enlace") para poder **listar** su contenido.
2. Además debe mantenerse **"Cualquiera con el enlace: Lector"** activo, para que **Airtable pueda descargar** las imágenes (Airtable no usa la sesión de Google del usuario).
3. Con ambos permisos activos, se construye la URL `https://drive.google.com/thumbnail?id={fileId}&sz=w1920` por cada imagen y se sube al campo `Archivos adjuntos` vía API (`update_records_for_table`).
4. Airtable descarga y aloja la imagen en su propio servidor — no depende de que el link de Drive seguir vivo después.

### Proyectos con fotos migradas en esta sesión
`CUL-02`, `CUL-03` (50 fotos), `CUL-08`, `DEP-01`, `EDU-01`, `EDU-02`, `EDU-05`, `HOT-02` (38 fotos), `HOT-03`, `IND-02`, `INF-05`, `INF-06`, `OFI-07`, `OFI-11`, `RET-05`, `RET-08`, `RET-09`, `SAL-01`, `SAL-08`, `SAL-09`, `SAL-10`, `SAL-11`, `SAL-13`, `SAL-14`, `VIV-08`, `VIV-10`, `VIV-12`, `VIV-13`, `VIV-14`, `VIV-15`.

### Pendiente / sin resolver
- **`RET-10`**: sus 3 fotos existen en la carpeta local pero no se encontraron en la carpeta de Drive compartida — falta subirlas a Drive (o cargarlas a mano en Airtable) antes de marcar `Publicado`.
- **`RET-08`**: la carpeta de Drive dice "Salón VIP Banco de Chile Aeropuerto NPU"; Airtable dice "Locales VIP y Comerciales Aeropuerto NPU". Nombres no coinciden — revisar cuál es el correcto.
- **`OFI-01`**: tenía fotos que resultaron ser de otro proyecto (mal codificadas/mezcladas) y se eliminaron. Sigue sin fotos propias — pendiente conseguir las correctas.
- Proyectos sin ninguna foto disponible ni en Drive ni localmente (mayoría de los ~50 restantes) — quedan con `Tiene imágenes` y `Publicado` desmarcados hasta que se consiga material.

---

## 6. Conexión con la web (Claude Design)

**Estado: preparada, aún no verificada en producción.** Se le entregaron a Design las instrucciones para conectar en una página de prueba antes de reemplazar el portafolio actual (que tiene ~17 proyectos cargados a mano con imágenes propias).

### Endpoint y filtro
```
GET https://api.airtable.com/v0/appcfnhyOaMOMJjsc/Proyectos?filterByFormula={Publicado}=1
Authorization: Bearer {AIRTABLE_TOKEN}
```

### Notas para Design
- Solo debe traer registros con `Publicado = 1`.
- Las URLs de adjuntos de Airtable **expiran y se regeneran** — la consulta debe hacerse en cada carga de página (server-side) o con revalidación periódica, nunca cachear la URL en el build estático.
- Antes de borrar las ~17 entradas manuales existentes en Design, verificar en una ruta de prueba (`/portafolio-test` o similar) que los datos y fotos se ven bien.

### Prueba de conexión — resultado (2026-07-13)

✅ **Verificada y funcionando.** Se probó la conexión en una página de prueba de Design.

**Limitación arquitectónica encontrada:** Design solo genera HTML/JS que corre en el navegador del cliente — no tiene backend propio ni maneja variables de entorno secretas. Por lo tanto:
- No puede hacer fetch server-side.
- No puede usar `AIRTABLE_TOKEN` como env var de forma segura.
- Cualquier token puesto en el código quedaría visible para quien inspeccione la página.

**Solución usada para la prueba:** el usuario pegó el token manualmente en el código de la página de prueba (visible solo en su sesión de edición privada, no desplegada públicamente). Como el token tiene scope `data.records:read` (solo lectura), el riesgo de un uso indebido durante la prueba es acotado — no permite modificar ni borrar datos, aunque sí expondría información no publicada si la página fuera pública.

**Resultado:** el layout, los datos y las imágenes se ven correctamente con esta configuración de prueba.

### Pendiente
- **Implementación real y segura**: pasarle esto a *Code* (o herramienta equivalente con backend/hosting de funciones serverless) para que:
  1. Mueva el fetch a server-side.
  2. Use `AIRTABLE_TOKEN` como variable de entorno de servidor (nunca visible en el navegador).
  3. Reemplace la página de prueba por la página real del portafolio.
  4. Borre las ~17 entradas manuales con imágenes cargadas a mano en Design, una vez reemplazadas por la conexión dinámica.
- Decidir si conviene además migrar el Excel a Google Sheets para lectura en vivo, o mantenerlo como respaldo secundario (Airtable ya es la fuente autoritativa).

### Decisión del usuario (2026-07-13)
El usuario decidió **afianzar primero el diseño** de la página (con Design) antes de pasar a la implementación real con Code. Mientras el diseño no esté conectado a Airtable, cualquier iteración de diseño sobre la página **real** actual seguirá arrastrando el contenido manual fijo — la libertad total de "rediseñar sin preocuparse del contenido" se logra recién después del paso con Code.

---

## 7. Archivos de referencia en este proyecto

- `Listado  de proyecctos para pagina web.xlsm` — Excel original, ahora secundario a Airtable. Contiene hoja `Proyectos Coordinados` (datos), `Tipologias`, `Documentación`, `Claude Log`.
- `Proyectos_para_Airtable.csv` — export usado para la importación inicial a Airtable (75 proyectos). Ya no es necesario mantenerlo actualizado; Airtable es ahora la fuente de verdad.
- `DEVLOG.md` — este archivo.

---

## 8. Próximos pasos sugeridos

1. Resolver `RET-10` y `RET-08` (ver sección 5).
2. Conseguir fotos para `OFI-01` y los ~50 proyectos sin material.
3. ~~Verificar la conexión API en una página de prueba de Design.~~ ✅ Hecho (2026-07-13).
4. Afianzar el diseño de la página en Design (en curso — decisión del usuario, ver sección 6).
5. Pasarle la implementación a Code: fetch server-side + `AIRTABLE_TOKEN` como env var segura + reemplazo de la página real + borrado de entradas manuales.
6. Considerar automatizar más allá de "Tiene imágenes" solo si se vuelve a repetir el patrón de inconsistencia (por ahora, `Publicado` se mantiene 100% manual a propósito).
