<div align="center">

# 🧩 UT03 · Funciones, objetos y bibliotecas

**Programación (0485)** · 1.º DAM · DAW · Curso 2026-2027

<img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python: 3.12+"> <img src="https://img.shields.io/badge/IDE-PyCharm-000000?style=for-the-badge&logo=pycharm&logoColor=white" alt="IDE: PyCharm"> <img src="https://img.shields.io/badge/Unidad-3%20de%209-0E8C83?style=for-the-badge" alt="Unidad: 3 de 9"> <img src="https://img.shields.io/badge/Actividades-16-0E8C83?style=for-the-badge" alt="Actividades: 16"> <img src="https://img.shields.io/badge/Estilo-PEP%208-FFD43B?style=for-the-badge" alt="Estilo: PEP 8">

*Divide el problema, reutiliza lo que ya existe y deja que los objetos trabajen por ti.*

</div>

---

## 👋 Bienvenida

En la UT02 escribías los programas de arriba abajo, de una sola pieza. En esta unidad aprenderás a **dividirlos en funciones** que hacen una sola cosa, a **repartirlos en módulos** y a **aprovechar el código que ya han escrito otros**, de la biblioteca estándar y de PyPI.

Además, darás el primer paso en la **programación orientada a objetos**. Descubrirás que en Python todo es un objeto, con su estado, su comportamiento y su identidad, y aprenderás a usar los de las clases que ya existen. En la UT04 crearás las tuyas.

> [!TIP]
> Aquí irán apareciendo las **soluciones corregidas** de las actividades, a medida que las corrijamos en clase.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((UT03))
    1 · Funciones y paso de parámetros
      🎮 A01
      🎟️ A02
      📝 A03
    2 · Módulos y bibliotecas
      🎲 A04
      🏆 A05
    3 · Programas organizados en funciones y módulos
      ✂️ A06
    4 · Uso del entorno de desarrollo
      🚌 A07
    5 · Fundamentos de la programación orientada a objetos
      📺 A08
    6 · Objetos de clases predefinidas
      🎧 A09
      🚗 A10
      🛒 A11
    7 · Constructores
      📅 A12
    8 · Métodos y propiedades
      👤 A13
      ✅ A14
      💬 A15
    9 · Llamadas a métodos de clase y estáticos
      🏷️ A16
```

## 🎯 Qué vas a aprender

- 🧩 **Funciones**: definición y llamada, cadena de documentación, anotaciones de tipo, parámetros por defecto, argumentos con nombre, excepciones y ámbito de las variables.
- 📦 **Módulos y bibliotecas**: `import`, la biblioteca estándar, tus propios módulos y los paquetes de PyPI con `pip` y `requirements.txt`.
- 🏗️ **Programas organizados**: descomposición de un problema, `main()` y el bloque `if __name__ == "__main__":`.
- 🐞 **El depurador de PyCharm**: puntos de ruptura, Step Into, Step Over, Step Out y la pila de llamadas.
- 🧱 **Objetos**: clase, objeto, atributo y método; estado, comportamiento e identidad (`==` frente a `is`).
- 🧰 **Clases predefinidas**: listas, tuplas, diccionarios, `date`, `timedelta`, `Decimal` y `Path`.
- 🏭 **Constructores y referencias**: cómo se crea un objeto y qué ocurre al asignarlo o al borrarlo con `del`.
- ⚙️ **Métodos**: los que devuelven un objeto nuevo, los que modifican el objeto y los de clase y estáticos.

## 🚀 Actividades

| | Actividad | Apartado | Qué practicas |
| :-: | --- | :-: | --- |
| 🎮 | **UT03_A01** · Funciones de un videojuego | 1.2 y 1.3 | Procedimientos y funciones con documentación y anotaciones de tipo |
| 🎟️ | **UT03_A02** · Entradas para un festival | 1.4 | Parámetros por defecto y argumentos con nombre |
| 📝 | **UT03_A03** · Formulario de registro de una aplicación | 1.6 y 1.7 | Excepciones lanzadas por las funciones y ámbito de las variables |
| 🎲 | **UT03_A04** · Tiradas de un juego de rol | 2.1 y 2.2 | `random`, semilla y formas de importar |
| 🏆 | **UT03_A05** · Clasificación de jugadores con rich | 2.3 y 2.4 | Módulo propio, paquete externo `rich` y `requirements.txt` |
| ✂️ | **UT03_A06** · Piedra, papel o tijera organizado en funciones | 3.1 a 3.3 | De un programa secuencial a funciones y módulos con `main()` |
| 🚌 | **UT03_A07** · Pila de llamadas del abono joven de transporte | 4.2 y 4.3 | Depurador y pila de llamadas |
| 📺 | **UT03_A08** · Clases y objetos de una plataforma de series | 5.2 a 5.5 | Clases, objetos, atributos, métodos e identidad |
| 🎧 | **UT03_A09** · Estadísticas de una lista de reproducción | 6.2 y 6.3 | Listas, tuplas, `sum()`, `max()` y `statistics` |
| 🚗 | **UT03_A10** · Cuenta atrás para el carné de conducir | 6.4 | `date` y `timedelta` |
| 🛒 | **UT03_A11** · Pedido de una tienda en línea | 6.5 y 6.6 | `Decimal` para los importes y `Path` para las rutas |
| 📅 | **UT03_A12** · Calendario de entregas y referencias | 7.1 a 7.3 | Constructores, `fromisoformat()`, referencias compartidas y `del` |
| 👤 | **UT03_A13** · Nombre de usuario para una red social | 8.1 y 8.3 | Métodos de cadenas y encadenamiento |
| ✅ | **UT03_A14** · Gestor de tareas pendientes | 8.2 y 8.4 | Métodos de listas y paso por referencia de objeto |
| 💬 | **UT03_A15** · Filtro de mensajes basura de un chat | 8.4 | Funciones que modifican la lista que reciben |
| 🏷️ | **UT03_A16** · Publicación con fecha y etiquetas sin tildes | 9.2 y 9.3 | `date.today()`, `datetime.now()`, `str.maketrans()` y `translate()` |

<details>
<summary>📋 <b>Lista de progreso</b>: cópiala en tu README y ve marcando lo que terminas</summary>

```markdown
- [ ] UT03_A01 · Funciones de un videojuego
- [ ] UT03_A02 · Entradas para un festival
- [ ] UT03_A03 · Formulario de registro de una aplicación
- [ ] UT03_A04 · Tiradas de un juego de rol
- [ ] UT03_A05 · Clasificación de jugadores con rich
- [ ] UT03_A06 · Piedra, papel o tijera organizado en funciones
- [ ] UT03_A07 · Pila de llamadas del abono joven de transporte
- [ ] UT03_A08 · Clases y objetos de una plataforma de series
- [ ] UT03_A09 · Estadísticas de una lista de reproducción
- [ ] UT03_A10 · Cuenta atrás para el carné de conducir
- [ ] UT03_A11 · Pedido de una tienda en línea
- [ ] UT03_A12 · Calendario de entregas y referencias
- [ ] UT03_A13 · Nombre de usuario para una red social
- [ ] UT03_A14 · Gestor de tareas pendientes
- [ ] UT03_A15 · Filtro de mensajes basura de un chat
- [ ] UT03_A16 · Publicación con fecha y etiquetas sin tildes
```

</details>

## ▶️ Cómo ponerlo en marcha

1. **Descárgalo**: botón **Code > Download ZIP**, o clónalo con Git:

   ```bash
   git clone https://github.com/jjta20/PROG-UT03.git
   cd PROG-UT03
   ```

2. **Ábrelo en PyCharm** con **File > Open** y elige como intérprete el del entorno virtual del proyecto (`.venv`).

3. **Instala los paquetes externos** con el fichero `requirements.txt`, como aprendiste en la unidad, en lugar de instalarlos uno a uno. En el terminal de PyCharm el entorno virtual ya está activo y basta con la última orden; en otro terminal, créalo (si no existe) y actívalo antes:

   | Windows PowerShell | Ubuntu |
   | --- | --- |
   | `python -m venv .venv` | `python3 -m venv .venv` |
   | `.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |
   | `pip install -r requirements.txt` | `pip install -r requirements.txt` |

## 🧠 Cómo sacarle partido

1. 🥊 **Pelea con el código antes de mirar la solución.** La corregida es un modelo, no la única respuesta: compárala con la tuya cuando la tuya ya funcione.
2. 🔮 **Predice antes de ejecutar.** Varias actividades piden adivinar la salida: escríbela, ejecuta el programa y explica la diferencia.
3. 🐞 **Usa el depurador, no solo `print()`.** Un punto de ruptura y la pila de llamadas te cuentan más que diez mensajes.
4. 🧪 **Rompe los ejemplos a propósito.** ¿Qué pasa si quitas un argumento, si importas un módulo que no existe o si usas `is` en lugar de `==`? Lee la traza entera, de abajo arriba.
5. 📚 **Pregunta a Python.** `help(str.split)` o `dir([])` en la consola responden antes que un buscador.

## 📏 Las reglas de la casa

Todo el código de este repositorio sigue las mismas normas, que son también las de tus entregas:

| Norma | Cómo se ve |
| --- | --- |
| PEP 8 | Sangría de 4 espacios, nombres en `snake_case`, `CONSTANTES` en mayúsculas y líneas de 79 caracteres como máximo. |
| Documentación | Cada programa empieza con su cadena de documentación, y cada función lleva la suya y sus anotaciones de tipo. |
| Funciones | Un único `return`, al final. |
| Bucles | Se controlan con su condición: sin `break` ni `continue`. |

## ✍️ Haz tu propio README

Un buen README es la **portada de tu trabajo**: lo primero que ve quien entra en tu repositorio, sea tu profesor, tu equipo o la empresa que te entreviste dentro de unos meses. Escribe el tuyo para las actividades de esta unidad. Algunas ideas:

- [ ] Un título con emoji y una frase que diga qué hay dentro.
- [ ] Insignias de [shields.io](https://shields.io) con el lenguaje y el número de actividades.
- [ ] La lista de progreso de las actividades, con las terminadas marcadas.
- [ ] Qué te ha costado más y cómo lo resolviste.
- [ ] Cómo se ejecuta, con los comandos en bloques de código.
- [ ] Un diagrama con [Mermaid](https://mermaid.js.org), que GitHub dibuja solo.

<details>
<summary>🧩 <b>Plantilla para empezar</b></summary>

~~~markdown
# 🧩 UT03 · Mis actividades

<img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python: 3.12+">

Soy **Tu nombre**, de 1.º DAW. Aquí guardo mis soluciones de la UT03, *Funciones, objetos y bibliotecas*.

## ✅ Progreso

- [x] UT03_A01 · Funciones de un videojuego
- [x] UT03_A02 · Entradas para un festival
- [ ] UT03_A03 · Formulario de registro de una aplicación
- [ ] …

## 💡 Lo que más me ha costado

Explica un error que tuviste y cómo lo encontraste.

## ▶️ Cómo ejecutarlo

```bash
python UT03_A01.py
```
~~~

</details>

---

<div align="center">

Hecho con 🐍 y ☕ por **Javier Torre Antúnez** · IES Arcipreste de Hita (Azuqueca de Henares) · Curso 2026-2027

*¿Dudas? Tráelas a clase: se resuelven mejor delante del código.*

</div>
