# Welcome to the virtual-study wiki!

<img width="1536" height="1024" alt="Estudio Virtual Interactivo" src="https://github.com/user-attachments/assets/d36dd9f1-fe1f-4b07-acb3-8b52c192cf3c" />

Desarrollado por:


Vanessa González, Sebastián González, Mariana Catalina Sandoval
Ingeniería Informática


Estructuras de Datos y Algoritmos - Primer corte

Msc. Ing. Cesar Augusto Vega

---
## El contenido a continuación es una plantilla generada con IA para referencia, ya ha sido modificada acorde a las necesidades del proyecto
---

## 🎯 El Problema
problema en detallezzz

---

## 📖 Descripción del Proyecto
- **Problema:** Los niños y jóvenes están perdiendo su curiosidad innata y sus capacidades de razonamiento.  
- **Solución:** VirtualStudy: La Plataforma educativa inmersiva estilo Khan Academy, implementada en Realidad Virtual.  
- **Objetivos:**  
  - **General:** Desarrollar una plataforma inmersiva de educación en RV.  
  - **Específicos:**  
    - Implementar autenticación de usuarios mediante Tablas Hash.  
    - Representar los cursos como listas y los prerrequisitos como un grafo dirigido.  
    - Gestionar navegación con pilas y notificaciones con colas.  
    - Diseñar un algoritmo de recomendación de cursos usando BFS/DFS.  

-**Limitaciones:**
Desarrollo del software RV
Tiempo
Hardware

-**Motivación:**
profunda curiosidad por la Realidad Virtual; importancia de la educación; transformar la edu para fomentar la curiosidad 
---

## 🛠️ Alcance del Primer Corte
- **Demo inicial:**  
  - Pseudocódigo y análisis algorítmico  
- **Próximos cortes:**  
  - Implementación funcional en Python
  - Demo

---

## 🏗️ Arquitectura del Sistema
- **Front-end (RV):** Unity/Unreal + librerías VR.  
- **Back-end:** Python/Java para algoritmos, API REST.  
- **Base de datos:** MySQL o Firebase.  

---

## 📂 Uso de Estructuras de Datos y Algoritmos
- **Listas:** almacenamiento de cursos y lecciones.  
- **Tablas Hash:** autenticación y datos de usuarios.  
- **Grafos:** prerrequisitos y rutas de aprendizaje.  
- **Pilas:** historial de navegación (cursos/lecciones accedidas previamente).  
- **Colas:** notificaciones.  
- **Algoritmos:**  
  - BFS para explorar recomendaciones cursos.  
  - Búsqueda con prefijos para buscar contenidos específicos.
  - Cifrado para almacenar contraseñas de manera segura.

---

## Pseudogódigo GCL

```gcl
# Estructuras de datos

const db := base_de_datos_externa
const N, M : int

# Tabla Hash para usuarios
var Users: array [0,N) of (username:int, password:int)

# Grafo global de prerrequisitos (dirigido)
const grafo_prerreq: array [0,M) of (origen:int, destino:int)

# Listas: cursos y lecciones de cada usuario
var cursos: list of int
var lecciones: list of string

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
  [] Users[i].username = user ->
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
# Búsqueda de cursos - uso de prefijos
fun buscar_contenido(prefijo:string, contenidos:list of string): resultados:list of string
  var r:list of string
  for c in contenidos do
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



# BFS en grafo para recomendaciones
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
---

## Roles

|Persona|Rol|Descripción de tareas|
|-|-|-|
|Vanessa González|por definir| por definir|
|Sebastián González| por definir| por definir|
|Mariana Sandoval| por definir| documentación y algo más|
