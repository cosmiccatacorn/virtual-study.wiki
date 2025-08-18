# Welcome to the virtual-study wiki!

<img width="1536" height="1024" alt="Estudio Virtual Interactivo" src="https://github.com/user-attachments/assets/d36dd9f1-fe1f-4b07-acb3-8b52c192cf3c" />

Desarrollado por:


Vanessa González, Sebastián González, Mariana Catalina Sandoval
IDs: 350977, 342821, 196099
Ingeniería Informática


Estructuras de Datos y Algoritmos - Primer corte

Msc. Ing. Cesar Augusto Vega
---
[Presentación en canva](https://www.canva.com/design/DAGwLHONQ4I/ueIzmgl0OWPOK7vYzcZThQ/edit?utm_content=DAGwLHONQ4I&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
---

## 🎯 El Problema

Los niños de ahora no aprenden igual, pues se enfrentan a un mundo donde las pantallas compiten por su atención. Ahora que su curiosidad y capacidad cognitiva van en picada, es necesario hacer **algo radical**.

El proyecto busca **transformar la educación en una experiencia más atractiva, inmersiva y divertida**. Así, los niños no solo aprenderán de forma más efectiva, sino que también desarrollarán motivación por el estudio, ya que la realidad virtual convierte el aprendizaje en un juego interactivo.

---

## 📖 Descripción del Proyecto
- **Problema:** Los niños y jóvenes están perdiendo su curiosidad innata y sus capacidades cognitivas.  
- **Solución:** VirtualStudy: La Plataforma educativa inmersiva estilo Khan Academy, implementada en Realidad Virtual.  
- **Objetivos:**  
  - **General:** Desarrollar una plataforma inmersiva de educación en RV.  
  - **Específicos:**  
    - Implementar autenticación de usuarios mediante Tablas Hash.  
    - Representar los cursos como listas y los prerrequisitos como un grafo dirigido.  
    - Gestionar navegación con pilas y notificaciones con colas.  
    - Diseñar un algoritmo de recomendación de cursos usando BFS/DFS.  

- **Limitaciones:**

- Limite de tiempo 
- Requerimiento de dispositivos de RV
- Conexión de internet estable
- Eficiencia de los algoritmos

- **Motivación:**


- Profunda curiosidad por la Realidad Virtual
- Importancia de la educación
- Transformar la educación para fomentar la curiosidad 
---

## 🛠️ Alcance del Primer Corte
- **Demo inicial:**  
  - Pseudocódigo y análisis algorítmico  
- **Próximos cortes:**  
  - Implementación funcional en Python
  - Demo en vivo!

---

## 📂 Uso de Estructuras de Datos y Algoritmos
- **Listas:** almacenamiento de cursos y lecciones.
<img width="778" height="301" alt="image" src="https://github.com/user-attachments/assets/a8a64bf4-7be5-4729-b8f0-c64b86bf23d6" />
  
- **Tablas Hash:** autenticación y datos de usuarios.
<img width="550" height="330" alt="image" src="https://github.com/user-attachments/assets/79fa3e70-2199-4d34-ae1f-e5ed7ca16ad0" />
  
- **Grafos:** prerrequisitos y rutas de aprendizaje.
<img width="268" height="154" alt="image" src="https://github.com/user-attachments/assets/4c3223e5-c9ff-4cdb-96c1-f93ecd38eb34" />
  
- **Pilas:** historial de navegación (cursos/lecciones accedidas previamente).  
<img width="600" height="315" alt="image" src="https://github.com/user-attachments/assets/c47f7949-77b5-46e1-9261-146503db19a2" />

- **Colas:** gesstión denotificaciones.
<img width="405" height="265" alt="image" src="https://github.com/user-attachments/assets/a97f6e8e-3171-4b1b-842d-712ffb10546c" />
  
- **Algoritmos:**  
  - BFS para explorar recomendaciones cursos.
<img width="640" height="333" alt="image" src="https://github.com/user-attachments/assets/5ed0beb2-ac5b-4d54-8d46-a2b80a5fb7f5" />

  - Búsqueda con prefijos para buscar contenidos específicos.
<img width="400" height="375" alt="image" src="https://github.com/user-attachments/assets/f6acd009-0c66-4eb4-ba89-1c3c598fca96" />

  - Cifrado modular para almacenar contraseñas de manera segura.
<img width="600" height="252" alt="image" src="https://github.com/user-attachments/assets/f92c2c25-bf84-480a-b73c-8323262ab0ab" />


---

## Pseudogódigo GCL

```gcl

# Estructuras de datos

const db := base_de_datos_externa
const N, M, MAX_CURSOS, MAX_LECCIONES, MAX_NOTIF : int

# Tabla Hash para usuarios
var Users: array [0,N) of (username:int, password:int)

# Grafo de prerrequisitos 
const grafo_prerreq: array [0,M) of (origen:int, destino:int)

# Listas: cursos y lecciones de cada usuario
var cursos: array [0, MAX_CURSOS) of int
var lecciones: array [0, MAX_LECCIONES) of int

# Pila: historial de navegación
var historial: stack of string

# Cola: notificaciones
var notificaciones: queue of string

# Algoritmos
# Manejo de cuentas/inicios de sesión

fun hash(h:int): k:int
  k := h % N
  return k

# Función de cifrado simple para proteger contraseñas
fun cifrar(pswrd:int): hashed:int
  hashed := (pswrd * 1315423911) % 99991
  return hashed


proc crear_cuenta(user:int, pswrd:int)
  var i:int
  i := hash(user)
  if Users[i].username = 0 ->
    Users[i].username := user
    Users[i].password := cifrar(pswrd)
    print("Cuenta creada con éxito")
  [] Users[i].username != 0 ->
    print("El usuario ya existe, intenta otro")
    var nuevoUser, nuevoPsw:int
    nuevoUser := leer_input()
    nuevoPsw := leer_input()
    crear_cuenta(nuevoUser, nuevoPsw)
  fi

fun logIn(user:int, pswrd:int): auth:bool
  var i:int
  i := hash(user)
  if (Users[i].username = user ^ Users[i].password = cifrar(pswrd)) ->
    return true
  [] return false
  fi

# Gestión de cursos
# Búsqueda de cursos - uso de prefijos (créditos aeva)
fun buscar_contenido(prefijo:string, contenidos:list of string):
  resultados:list of string
  var r:list of string
  do c in contenidos
    if c[0:|prefijo|] = prefijo -> r.append(c) fi
  od
  return r

#Visualizar cursos
proc ver_mis_cursos(usuario:int)
  if |cursos| > 0 ->
    print(cursos)
    historial.push("ver_mis_cursos")
    var option:int
    option := leer_option()
    if option = 0 -> seleccionar_curso(usuario)
    [] option = 1 -> main(usuario)
    fi
  [] print("No tienes cursos matriculados")
  fi


# Mostrar todos los cursos
proc explorar_cursos()
  print(grafo_prerreq)
  historial.push("explorar_cursos")


# Inscribir curso
proc matricular_curso(usuario:int, curso:int)
  if cumple_prerreq(curso) ->
    cursos.append(curso)
    print("Curso matriculado con éxito")
    historial.push("matricular_curso:" + toString(curso))
  [] print("No cumples prerrequisitos")
  fi

# Cancelar curso
proc cancelar_curso(usuario:int, curso:int)
  if curso ∈ cursos ->
    cursos.remove(curso)
    print("Curso cancelado")
    historial.push("cancelar_curso:" + toString(curso))
  [] print("Curso no está matriculado")
  fi

# Acceder a un curso matriculado
proc seleccionar_curso(usuario:int)
  print("Selecciona un curso")
  var curso:int
  curso := leer_option()
  if curso ∈ cursos ->
    seleccionar_leccion(usuario, curso)
  [] print("Curso no válido")
  fi

# Acceder a una lección del curso matriculado
proc seleccionar_leccion(usuario:int, curso:int)
  print("Lecciones del curso: " + toString(curso))
  historial.push("curso:" + toString(curso))
  var prefijo:string
  prefijo := leer_input()
  var sugerencias:list of string
  sugerencias := buscar_contenido(prefijo, lecciones)
  print("Resultados: " + toString(sugerencias))



# BFS en grafo para recomendaciones - crédito aeva
fun BFS(grafo:array [0,M), cursos:list of int, limite:int): recs:list of int
  var visitado: array [0,M) of bool
  var q: queue of int
  var recs: list of int
  for c in cursos do
    q.enqueue(c)
    visitado[c] := true
  od

  while (not q.isEmpty() ^ |recs| < limite) do
    var nodo:int
    nodo := q.dequeue()
    for arista in grafo do
      if arista.origen = nodo ^ not visitado[arista.destino] ->
        recs.append(arista.destino)
        q.enqueue(arista.destino)
        visitado[arista.destino] := true
      fi
    od
  od
  return recs
end


fun explorar_recomendaciones(usuario:int): recs:list of int
  recs := BFS(grafo_prerreq, cursos, 5)
  print("Recomendaciones: " + toString(recs))
  return recs


proc explorar_notificaciones()
  if |notificaciones| = 0 ->
    print("No tienes notificaciones")
  [] do [|notificaciones|=0 = false]
       var notif:string
       notif := notificaciones.dequeue()
       print("Notificación: " + notif)
     od
  fi


proc ver_perfil(usuario:int)
  try ->
    var datos := db[usuario]
    print(datos)
  [] print("Error al conectarse con la base de datos")
  fi

# Menu principal - Estructura switch case
proc main(usuario:int)
  var activo:bool
  activo := true
  do activo ->
    var option:int
    option := leer_option()
    if option = 0 -> ver_mis_cursos(usuario)
    [] option = 1 -> explorar_cursos()
    [] option = 2 -> explorar_recomendaciones(usuario)
    [] option = 3 -> explorar_notificaciones()
    [] option = 4 -> ver_perfil(usuario)
    [] option = 5 -> buscar_contenido()
    [] option = 6 -> activo := false 
    fi
  od


# Programa :)
start
  var usuario, contraseña:int
  var opt:int
  print("0 = LogIn, 1 = Crear cuenta, 2 = Salir")
  opt := leer_option()
  if opt = 0 ->
    if logIn(usuario, contraseña) -> 
      main(usuario) 
    fi
  [] opt = 1 -> crear_cuenta(usuario, contraseña)
  [] opt = 2 -> print("Saliendo del sistema")
  fi
end

```

*Nota: se ha usado GCL extendido a sugerencia de aeva, para facilitar el paso de pseudocódigo a Python*
---
## Análisis algorítmico
#### Big O:

* Hashing modular y cifrado: O(1)
* Tabla hash: O(n)
Nota: Se establece O(n) en caso de colisiones (más de un valor con el mismo hash), porque su caso promedio es O(1) 
* BFS (Breath First Search): O(V+E)
* Pilas y colas (i.e.: Notificaciones e historial): O(1)
* Listas: Acceso por índice O(1); Matricular curso O(1) -va al final; Eliminar curso O(n) -busca linealmente y elimina
* Búsqueda por prefijos: O(n*m) (donde n es el largo de la lista donde se busca y m el largo del prefijo)
