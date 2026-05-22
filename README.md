```markdown
#  Auditoría de Permisos de Archivos en Sistemas Linux

##  Descripción del Proyecto
Como analista de seguridad, realicé una auditoría exhaustiva del sistema de archivos en un entorno Linux para garantizar que todos los accesos coincidan estrictamente con las políticas de autorización de la organización. 

El objetivo principal fue identificar configuraciones de acceso incorrectas, como permisos de escritura excesivos para usuarios no autorizados o directorios confidenciales expuestos. Aplicando el **Principio de Menor Privilegio (Principle of Least Privilege)**, utilicé comandos avanzados de Linux para corregir vulnerabilidades y robustecer la seguridad del sistema.

---

##  1. Comprobación de Detalles de Archivos y Directorios

Para examinar la estructura actual y los permisos detallados de todos los archivos y subdirectorios, ejecuté el comando `ls -la` dentro del directorio objetivo:

```bash
user@linux-environment:~/projects$ ls -la

```

### Salida del Sistema (Terminal Output):

```text
total 32
drwxr-xr-x 3 researcher2 research_team 4096 May 22 19:27 .
drwxr-xr-x 3 researcher2 research_team 4096 May 22 20:05 ..
-rw-w----- 1 researcher2 research_team   46 May 22 19:27 .project_x.txt
drwx--x--- 2 researcher2 research_team 4096 May 22 19:29 drafts
-rw-rw-rw- 1 researcher2 research_team   46 May 22 19:27 project_k.txt
-rw-r----- 1 researcher2 research_team   46 May 22 19:27 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 May 22 19:27 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 May 22 19:27 project_t.txt

```

>  **Nota Técnica:** El argumento `-l` permite listar los elementos en formato largo (permisos, propietario, grupo), mientras que el argumento `-a` asegura el descubrimiento de archivos ocultos (aquellos que comienzan con un punto `.`).

---

##  2. Desglose de la Cadena de Permisos

Tomando como referencia la carpeta confidencial `drafts`, se analizó su cadena de 10 caracteres (`drwx--x---`):

| Caracteres | Tipo / Categoría | Permisos Asignados | Descripción Técnica |
| --- | --- | --- | --- |
| `1` | Tipo de Archivo | `d` | Indica que el elemento es un **Directorio**. |
| `2-4` | Propietario (`user`) | `rwx` | **Lectura, Escritura y Ejecución.** Control total. |
| `5-7` | Grupo (`group`) | `--x` | **Solo Ejecución.** Permitía inicialmente ingresar a la carpeta. |
| `8-10` | Otros (`others`) | `---` | **Ninguno.** Usuarios externos no tienen ningún acceso. |

---

##  3. Acciones de Remediación y Endurecimiento (Hardening)

###  Modificación de Permisos en Archivos Expuestos (`project_k.txt`)

La política de la organización prohíbe que usuarios clasificados como "Otros" tengan acceso de escritura. Se detectó que `project_k.txt` violaba la norma (`-rw-rw-rw-`).

* **Comando aplicado:**
```bash
chmod o-w project_k.txt

```


* **Resultado de verificación:**
```text
-rw-rw-r-- 1 researcher2 research_team   46 May 22 19:27 project_k.txt

```


*Se revocó con éxito el bit de escritura (`w`) para la categoría de otros.*

###  Control de Accesos en Archivos Ocultos Archivados (`.project_x.txt`)

El archivo oculto `.project_x.txt` requería que nadie tuviera permisos de escritura, pero el usuario y el grupo debían mantener acceso de lectura.

* **Comando aplicado:**
```bash
chmod u-w,g-w .project_x.txt

```


* **Resultado de verificación:**
```text
-r--r----- 1 researcher2 research_team   46 May 22 19:27 .project_x.txt

```



###  Aislamiento de Directorios Confidenciales (`drafts`)

Por razones de seguridad, únicamente el usuario propietario debe poder acceder al contenido de la carpeta de borradores, revocando el acceso previo del grupo.

* **Comando aplicado:**
```bash
chmod g-x drafts

```


* **Resultado de verificación:**
```text
drwx------ 2 researcher2 research_team 4096 May 22 19:29 drafts

```


*Al remover el bit de ejecución (`x`), los miembros del grupo ya no pueden listar ni ingresar al directorio.*

---

##  Resumen de la Auditoría

A través de estas acciones de remediación, alineé con éxito los permisos del sistema con las políticas de control de acceso corporativas. El uso preciso de `ls -la` y `chmod` permitió corregir configuraciones riesgosas, mitigando de forma efectiva la posibilidad de fugas de información o alteraciones maliciosas de documentos críticos para el equipo de investigación.

```

### Por qué cambia un 100% con esto:
* **Tablas de permisos:** En lugar de poner un texto largo explicando la cadena de 10 caracteres, la tablita de Markdown hace que un reclutador entienda qué sabés de un solo vistazo.
* **Separadores y negritas:** Hacen que el documento tenga "aire" y sea fácil de scrollear.
* **Bloques de texto informativos (`> `):** GitHub renderiza los bloques de cita con una barra lateral gris muy estética, ideal para meter aclaraciones técnicas. 

Copiando esto en el `README.md` de tu nuevo repo, va a estar a la altura del resto de tu portfolio.

```
