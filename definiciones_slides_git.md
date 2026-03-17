# Definiciones de Diapositivas — Git en Profundidad

**Nombre del curso:** Git en profundidad  
**Sistema de diseño:** Terminal-Academia (oscuro)  
**Total de diapositivas:** 40  

---

## 🟢 BLOQUE 1 — Rompiendo el Modelo Mental Incorrecto

---

### Diapositiva 1
**Capítulo:** Módulo 1  
**Nombre del curso:** Git en profundidad  
**Título:** Introducción — Elementos fundamentales de Git  
**Tipo:** Portada de módulo  

---

### Diapositiva 2
**Capítulo:** Módulo 1  
**Título:** ¿Qué es realmente un commit en Git?  
**Tipo:** Texto centrado destacado  
**Contenido:**  
Texto principal centrado en bloque destacado:  
> "Hoy quiero que entendamos algo fundamental: En Git, todo gira alrededor del commit. Si entiendes qué es un commit, empiezas a entender Git."

Énfasis visual en: **"todo gira alrededor del commit"**

---

### Diapositiva 3
**Título:** Un commit representa un estado completo  
**Tipo:** Lista + Grafo SVG lineal  
**Contenido:**  
Lista de puntos:
- Representa el estado completo del repositorio en un momento dado.
- No es "una lista de cambios".
- No es "un parche".
- No es "lo que modificaste".

Texto final destacado: **"Es una fotografía completa del proyecto en ese instante."**

**Elemento visual obligatorio:** Grafo lineal de commits:  
`C1 ← C2 ← C3`  
Cada commit: círculo con hash corto (ej: a1b2c3). Cada commit apunta a una carpeta etiquetada v1, v2, v3. Muestra que cada commit apunta a un estado completo distinto.

---

### Diapositiva 4
**Título:** Git no guarda cambios  
**Tipo:** Dos columnas: NO hace vs SÍ hace  
**Contenido:**  
Columna izquierda (lo que Git NO hace):
- "agregué esta línea"
- "borré este archivo"
- "modifiqué esta función"

Columna derecha (lo que Git SÍ hace):
- El conjunto completo de archivos tal como existen en ese momento.

Texto adicional: "Si haces 10 commits, Git tiene 10 estados completos del proyecto."  
Nota pequeña al pie: "Git utiliza técnicas internas para optimizar espacio (se verá más adelante)."

---

### Diapositiva 5
**Título:** ¿Qué es un commit internamente?  
**Tipo:** Grafo SVG lineal con cajas de información  
**Contenido:**  
Grafo de 4 commits: `C1 ← C2 ← C3 ← C4`  
Hashes cortos realistas (ej: f3a1c9, d4e8a1, 9c2b7f, 1a5d3e).  
Debajo o al costado de cada commit, una caja con:
- Commit padre
- Autor
- Fecha
- Mensaje

Ejemplo en el commit C3:
```
Commit:  9c2b7f
Padre:   d4e8a1
Autor:   Juan Pérez
Fecha:   2026-01-15
Mensaje: "Agrega validación de login"
```

---

### Diapositiva 6
**Título:** ¿Y qué pasa cuando hay más de un padre?  
**Tipo:** Grafo SVG animado por pasos (merge)  
**Contenido:**  
Animación progresiva por clicks:

- **Estado inicial:** Grafo lineal: `C1 ← C2 ← C3`
- **Click 1:** Aparece C4 que diverge desde C2 (rama paralela)
- **Click 2:** Aparece C5 (commit de merge) con dos padres: C3 y C4

Reglas visuales:
- Todos los commits son círculos.
- Las flechas apuntan hacia atrás (hacia los padres).
- El commit de merge (C5) debe mostrar claramente sus dos padres.
- C4 y la rama en distinto color (ámbar o cyan).

---

### Diapositiva 7
**Título:** La historia de Git es un grafo, no una línea  
**Tipo:** Dos columnas comparativas  
**Contenido:**  
Columna izquierda — "Modelo lineal (incorrecto)":
- Representación visual de línea recta: `C1 → C2 → C3 → C4`
- Etiqueta: "Así lo imaginamos"

Columna derecha — "DAG: Directed Acyclic Graph (correcto)":
- Representación visual de grafo con rama y merge
- Etiqueta: "Así lo almacena Git"

Nota al pie: "DAG = Directed Acyclic Graph. Dirigido, sin ciclos, con múltiples caminos posibles."

---

## 🔵 BLOQUE 2 — La Base de Datos de Objetos

---

### Diapositiva 8
**Capítulo:** Módulo 2  
**Nombre del curso:** Git en profundidad  
**Título:** La Base de Datos de Objetos  
**Tipo:** Portada de módulo  

---

### Diapositiva 9
**Título:** Git es una base de datos  
**Tipo:** Texto + caja de código  
**Contenido:**  
Texto principal: "Cuando ejecutas `git init`, Git crea una carpeta `.git`. Todo lo que Git sabe sobre tu repositorio vive ahí."

Estructura de la carpeta `.git`:
```
.git/
├── objects/     ← la base de datos de objetos
├── refs/        ← referencias (ramas, tags)
├── HEAD         ← dónde estás tú
└── config       ← configuración del repo
```

Énfasis: la carpeta `objects/` es el corazón del sistema.

---

### Diapositiva 10
**Título:** Content-Addressable Storage  
**Tipo:** Concepto central con énfasis visual  
**Contenido:**  
Definición destacada:  
> "Cada objeto en Git se identifica por el hash SHA-1 de su contenido."

Explicación:
- El mismo contenido siempre produce el mismo hash.
- Si el contenido cambia, el hash cambia completamente.
- Git usa los primeros 2 caracteres como carpeta y los 38 restantes como nombre de archivo.

Ejemplo visual:
```
Contenido: "hola mundo"
Hash:      8b1a9953c4611296a827abf8c47804d7e6c49c6b

→ .git/objects/8b/1a9953c4611296a827abf8c47804d7e6c49c6b
```

---

### Diapositiva 11
**Título:** Los 4 tipos de objetos en Git  
**Tipo:** Cards en grid 2x2  
**Contenido:**  
4 cards:
1. **blob** — Contenido de archivos
2. **tree** — Estructura de directorios
3. **commit** — Nodo histórico
4. **tag** — Etiqueta nombrada

Nota: "En este módulo veremos los tres primeros, que son los fundamentales."  
Énfasis visual diferente para los 3 que se verán vs el tag (más opaco).

---

### Diapositiva 12
**Título:** Blob — Cómo Git guarda archivos  
**Tipo:** Dos columnas  
**Contenido:**  
Columna izquierda — "Un blob contiene":
- Solo el contenido del archivo (bytes puros)

Columna izquierda — "Un blob NO contiene":
- El nombre del archivo ✗
- La ruta donde está ✗
- La fecha de modificación ✗
- Quién lo modificó ✗

Columna derecha — Ejemplo de comando:
```bash
echo "hola mundo" | git hash-object --stdin
# → 8b1a9953c4611296a827...
```

Nota destacada: "Si dos archivos distintos tienen el mismo contenido → Git los almacena como un solo blob."

---

### Diapositiva 13
**Título:** Tree — Cómo Git guarda directorios  
**Tipo:** Diagrama de árbol + lista  
**Contenido:**  
Descripción: "Un tree mapea nombres a blobs o a otros trees."

Cada entrada de un tree contiene:
- Modo (archivo regular, ejecutable, symlink...)
- Tipo (blob o tree)
- Hash del objeto al que apunta
- Nombre del archivo o directorio

Elemento visual: árbol jerárquico:
```
tree raíz
├── blob: README.md  → a1b2c3
├── blob: index.html → d4e5f6
└── tree: src/
    ├── blob: main.py   → g7h8i9
    └── blob: utils.py  → j0k1l2
```

---

### Diapositiva 14
**Título:** Commit — El nodo histórico  
**Tipo:** Lista estructurada  
**Contenido:**  
"Un commit contiene:"
- Puntero al tree raíz del proyecto en ese momento
- Puntero(s) al commit padre
- Nombre y email del autor
- Nombre y email del committer
- Fecha y hora
- Mensaje del commit

Énfasis: **"El commit no guarda archivos directamente. Apunta a un tree que los representa."**

Distinción autor/committer: "El autor escribió el código. El committer lo incorporó al repo. Pueden ser personas distintas."

---

### Diapositiva 15
**Título:** Cómo se conectan blob, tree y commit  
**Tipo:** Diagrama de flujo descendente  
**Contenido:**  
Diagrama visual completo (de arriba a abajo o de izquierda a derecha):

```
commit f3a1c9
    └──→ tree raíz (9b2c4d)
              ├──→ blob README.md  (a1b2c3)
              ├──→ blob index.html (d4e5f6)
              └──→ tree src/ (g7h8i9)
                        ├──→ blob main.py   (j0k1l2)
                        └──→ blob utils.py  (m3n4o5)
```

Texto al pie: "Seguir esta cadena es todo lo que Git necesita para reconstruir cualquier versión de tu proyecto."

---

### Diapositiva 16
**Título:** El segundo commit — Reutilización en acción  
**Tipo:** Diagrama comparativo dos commits  
**Contenido:**  
Mostrar dos commits lado a lado:

**Commit 1 (inicial):** apunta a tree raíz con 3 archivos.  
**Commit 2 (solo cambió main.py):**
- Nuevo blob para main.py ← nuevo
- Mismo blob para README.md ← reutilizado
- Mismo blob para utils.py ← reutilizado
- Nuevo tree src/ (por el cambio) ← nuevo
- Nuevo tree raíz ← nuevo

Énfasis: Los objetos reutilizados se muestran con color diferente.  
Texto: "Git no duplica lo que no cambió. Solo crea objetos nuevos para lo que realmente cambió."

---

## 🟣 BLOQUE 3 — Propiedades Fundamentales

---

### Diapositiva 17
**Capítulo:** Módulo 3  
**Nombre del curso:** Git en profundidad  
**Título:** Propiedades Fundamentales  
**Tipo:** Portada de módulo  

---

### Diapositiva 18
**Título:** Inmutabilidad — Los objetos no se editan  
**Tipo:** Concepto central con ejemplo  
**Contenido:**  
Texto principal: "Una vez que Git crea un objeto, ese objeto nunca cambia. No puedes modificarlo."

¿Por qué? — Explicación visual:
- El hash de un objeto depende de su contenido.
- Si el contenido cambia → el hash cambia → es un objeto diferente.
- Por definición, un hash dado tiene un contenido fijo para siempre.

Efecto avalancha (caja destacada):  
"Cambiar un solo carácter produce un hash completamente distinto."

---

### Diapositiva 19
**Título:** git commit --amend no edita, crea  
**Tipo:** Diagrama de dos estados (antes / después)  
**Contenido:**  
**Antes de --amend:**
```
main → commit A (hash: f3a1c9)
```

**Después de --amend:**
```
main → commit A' (hash: 7b2d4f)  ← nuevo commit
       commit A  (hash: f3a1c9)  ← sigue existiendo, sin referencias
```

Texto: "El commit original sigue en la base de datos. Solo pierde su referencia."  
Nota: "El garbage collector lo limpiará semanas después."

---

### Diapositiva 20
**Título:** Reutilización estructural — Structural Sharing  
**Tipo:** Diagrama de árbol compartido  
**Contenido:**  
Texto principal: "Si el contenido no cambió, el objeto ya existe. Git solo guarda una referencia nueva."

Diagrama: dos commits que comparten la mayoría de sus blobs/trees.  
- Los objetos compartidos se muestran con línea punteada conectando ambos commits.
- Los objetos nuevos se muestran en verde.

Datos concretos:  
"Si tienes 1000 archivos y cambias 1:  
→ 1 nuevo blob  
→ 2-3 nuevos trees  
→ 1 nuevo commit  
→ 996+ objetos reutilizados"

---

### Diapositiva 21
**Título:** Por qué Git es tan rápido  
**Tipo:** Comparación de rendimiento  
**Contenido:**  
Dos columnas:

**Sistema basado en diffs (SVN, CVS):**  
Para ver el estado en el commit 500 de un repo con 1000 commits:  
→ Aplicar 500 diffs en cadena  
→ Complejidad: O(n)

**Git (content-addressable):**  
Para ver el estado en cualquier commit:  
1. Leer el objeto commit (1 archivo)
2. Seguir el puntero al tree raíz
3. Leer los blobs necesarios  
→ Acceso directo, sin recorrer historia  
→ Complejidad: O(archivos en ese commit)

Texto final destacado: "Git no rebobina. Salta directamente."

---

## 🟡 BLOQUE 4 — Cómo se Construye un Commit

---

### Diapositiva 22
**Capítulo:** Módulo 4  
**Nombre del curso:** Git en profundidad  
**Título:** Cómo se Construye un Commit  
**Tipo:** Portada de módulo  

---

### Diapositiva 23
**Título:** Los tres espacios de Git  
**Tipo:** Diagrama de flujo horizontal (3 zonas)  
**Contenido:**  
Tres zonas de izquierda a derecha con flechas entre ellas:

```
Working Directory  →(git add)→  Index (Staging Area)  →(git commit)→  Repositorio (.git)
```

Descripción breve de cada zona:
- **Working Directory:** Donde editas. Tu sistema de archivos normal. Mutable.
- **Index:** El próximo commit en construcción. Controlado por ti.
- **Repositorio:** La base de datos de objetos. Inmutable.

---

### Diapositiva 24
**Título:** Working Directory — El espacio donde trabajas  
**Tipo:** Lista simple  
**Contenido:**  
- Es el directorio de tu proyecto en tu sistema de archivos.
- Git lo monitorea pero no registra cambios automáticamente.
- Puedes crear, modificar, renombrar y borrar archivos libremente.
- Git solo registra lo que tú explícitamente le indiques.

Caja destacada: "Git no hace autoguardado. Tú controlas qué entra al historial y cuándo."

---

### Diapositiva 25
**Título:** El Index — El próximo commit en construcción  
**Tipo:** Concepto central con analogía  
**Contenido:**  
Definición: "El index es una representación del tree que se convertirá en el tree raíz de tu próximo commit."

Analogía visual: "El index es como el área de empaque antes de enviar un paquete. Tú decides qué meter en cada caja antes de sellarlo."

Por qué existe:
- Modificar 5 archivos y hacer commits separados por grupos lógicos.
- Incluir solo algunas líneas de un archivo (`git add -p`).
- Revisar exactamente qué va en el commit antes de crearlo (`git diff --staged`).

---

### Diapositiva 26
**Título:** Estados de un archivo en Git  
**Tipo:** Diagrama de estados (ciclo)  
**Contenido:**  
Diagrama de transición de estados:

- **Untracked** → git add → **Staged**
- **Staged** → git commit → **Committed**
- **Committed** → editar archivo → **Modified**
- **Modified** → git add → **Staged**

Descripción de cada estado:
- **Untracked:** Git no lo sigue.
- **Staged:** En el index, listo para el próximo commit.
- **Modified:** Rastreado, pero hay diferencias entre working dir e index.
- **Committed:** El index y el último commit tienen el mismo contenido.

---

### Diapositiva 27
**Título:** Qué ocurre exactamente al hacer git commit  
**Tipo:** Diagrama de flujo por pasos (animado)  
**Contenido:**  
Pasos animados progresivamente (un click por paso):

1. Git lee el index.
2. Crea blobs para los archivos que cambiaron (los sin cambio ya existen).
3. Construye los objetos tree desde los directorios más profundos hacia la raíz.
4. Crea el objeto commit con: tree raíz + padre + autor + fecha + mensaje.
5. Actualiza el archivo de la rama actual con el hash del nuevo commit.

Texto al pie: "El working directory no se modifica durante el commit."

---

### Diapositiva 28
**Título:** HEAD y las ramas  
**Tipo:** Diagrama de referencias  
**Contenido:**  
Diagrama de punteros:
```
HEAD → main → commit C3 (hash: f3a1c9)
```

Explicación:
- Una rama es simplemente un archivo de texto con el hash del último commit.
- HEAD apunta a la rama activa.
- Crear una rama es instantáneo: solo se crea un archivo nuevo con un hash.

Cuadro de código:
```
.git/HEAD          → ref: refs/heads/main
.git/refs/heads/main → f3a1c9...
```

Nota: "Por eso crear una rama en Git es instantáneo, a diferencia de otros sistemas."

---

## 🟠 BLOQUE 5 — Merge Correctamente Explicado

---

### Diapositiva 29
**Capítulo:** Módulo 5  
**Nombre del curso:** Git en profundidad  
**Título:** Merge Correctamente Explicado  
**Tipo:** Portada de módulo  

---

### Diapositiva 30
**Título:** Merge no es magia  
**Tipo:** Texto destacado + caja de contexto  
**Contenido:**  
Texto principal:  
> "La mayoría le tiene miedo al merge porque no entiende qué hace. Una vez que lo entiendes, deja de ser intimidante."

Punto central: "Git usa un algoritmo determinístico y predecible llamado three-way merge."

Anticipo: "Los conflictos no son aleatorios. Son situaciones específicas y predecibles."

---

### Diapositiva 31
**Título:** El merge de tres vías (three-way merge)  
**Tipo:** Diagrama de tres snapshots  
**Contenido:**  
Diagrama visual de los tres snapshots que Git compara:

```
      Ancestro común
      /            \
   Rama A         Rama B
      \            /
       Resultado del merge
```

Los tres snapshots:
1. **Ancestro común:** el commit donde las dos ramas divergieron.
2. **Rama A:** el estado actual (donde se hace el merge).
3. **Rama B:** la rama que se está incorporando.

Texto: "Git compara cada archivo en los tres snapshots para decidir qué hacer."

---

### Diapositiva 32
**Título:** La lógica del three-way merge  
**Tipo:** Tabla o lista de casos  
**Contenido:**  
Cuatro casos posibles para cada archivo:

| Situación | Resultado |
|---|---|
| Igual en A, B y ancestro | Sin cambio |
| Solo A modificó | Se usa la versión de A |
| Solo B modificó | Se usa la versión de B |
| Ambos A y B modificaron la misma línea | **CONFLICTO** |

Énfasis: "Solo el último caso produce un conflicto. Los primeros tres Git los resuelve solo."

---

### Diapositiva 33
**Título:** El ancestro común — La pieza clave  
**Tipo:** Diagrama + explicación  
**Contenido:**  
Problema planteado: "Si A y B modificaron la misma línea con valores distintos, ¿cómo sabe Git de quién es el cambio sin una base de comparación?"

Con el ancestro:
- Línea en el ancestro: `X`
- Línea en A: `Y`
- Línea en B: `Z`
- Git puede razonar: "A cambió X→Y, B cambió X→Z. Ambos modificaron. Conflicto."

Sin el ancestro (merge de dos vías):
- Git no puede saber si `Y` fue un cambio de A o si `Z` fue un cambio de B.
- No puede atribuir responsabilidad.

---

### Diapositiva 34
**Título:** Cómo Git encuentra el ancestro común  
**Tipo:** Grafo animado  
**Contenido:**  
Grafo de commits mostrando dos ramas:

```
C1 ← C2 ← C3 ← C4  (main)
       ↑
       └── C5 ← C6  (feature)
```

C2 es el LCA (Lowest Common Ancestor) = el ancestro común.

Explicación: "Git recorre el DAG para encontrar el commit más reciente que sea ancestro de ambas ramas."

Nota: "En historiales complejos con merges previos puede haber múltiples candidatos. Git usa el algoritmo 'recursive merge' para resolverlo."

---

### Diapositiva 35
**Título:** ¿Por qué ocurren los conflictos?  
**Tipo:** Concepto central desmitificador  
**Contenido:**  
Definición exacta:  
> "Un conflicto ocurre cuando las dos ramas modificaron **las mismas líneas** del **mismo archivo**, con valores distintos."

Eso es todo. No más, no menos.

Aclaraciones:
- Dos ramas modificando líneas distintas del mismo archivo → sin conflicto.
- Dos ramas modificando el mismo archivo en secciones distintas → sin conflicto.
- Solo hay conflicto cuando hay solapamiento en las mismas líneas.

Texto final: "Los conflictos son predecibles. No son un error de Git ni tuyo. Son decisiones que requieren conocimiento del dominio."

---

### Diapositiva 36
**Título:** Los marcadores de conflicto  
**Tipo:** Caja de código + explicación  
**Contenido:**  
Cuando hay conflicto, Git modifica el archivo así:

```
<<<<<<< HEAD
versión de tu rama actual
=======
versión de la rama que estás incorporando
>>>>>>> feature-branch
```

Explicación de cada sección:
- `<<<<<<< HEAD` — inicio del conflicto, versión de tu rama
- `=======` — separador entre las dos versiones
- `>>>>>>> feature-branch` — versión de la rama que incorporas

"Tu trabajo: editar el archivo, decidir qué queda, eliminar los marcadores."

---

### Diapositiva 37
**Título:** Resolver un conflicto paso a paso  
**Tipo:** Diagrama de flujo por pasos  
**Contenido:**  
Pasos numerados:

1. `git merge rama-b` → Git reporta conflictos
2. Abrir los archivos en conflicto con el editor
3. Buscar los marcadores `<<<<<<<` y resolver cada sección
4. Guardar el archivo sin los marcadores
5. `git add archivo-resuelto`
6. Repetir 2-5 para cada archivo en conflicto
7. `git commit` → completa el merge

Nota: "Si quieres abortar el merge en cualquier punto: `git merge --abort`"

---

## Cierre

---

### Diapositiva 38
**Título:** Resumen — Lo que aprendiste  
**Tipo:** Lista estructurada por bloques  
**Contenido:**  
Resumen por módulo:

- **Módulo 1:** Git guarda snapshots, no diffs. La historia es un DAG.
- **Módulo 2:** Git tiene 4 tipos de objetos: blob, tree, commit, tag. Todo identificado por hash.
- **Módulo 3:** Objetos inmutables. Structural sharing. Acceso directo a cualquier estado.
- **Módulo 4:** Working dir → Index → Repositorio. Ramas son punteros. HEAD eres tú.
- **Módulo 5:** Three-way merge. Ancestro común. Conflictos son predecibles.

---

### Diapositiva 39
**Título:** El modelo mental correcto  
**Tipo:** Texto destacado central  
**Contenido:**  
Texto principal grande:  
> "Ahora no memorizas comandos. Razonas sobre qué hace Git."

Subtexto: "Cada comando de Git es una operación sobre el grafo de objetos. Una vez que lo ves así, todo encaja."

Diagrama de resumen visual (opcional): `commit → tree → blobs` con el DAG de fondo.

---

### Diapositiva 40
**Título:** Cierre del módulo  
**Capítulo:** Módulo 5  
**Nombre del curso:** Git en profundidad  
**Tipo:** Portada de cierre  
**Contenido:**  
Texto central: "Gracias por completar el módulo."  
Subtexto: "Con estos fundamentos, cualquier comando de Git tiene sentido."  
Invitación: "El próximo módulo: Branches, Rebase y Cherry-pick en profundidad."
