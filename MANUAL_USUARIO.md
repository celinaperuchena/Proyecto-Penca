# 📘 Manual de Usuario — Penca del Mundial 2026

Guía simple para usar el sistema sin necesidad de saber programación.
Si buscás la guía de instalación técnica, mirá [README.md](README.md).

---

## ¿Qué es esto?

Es una página web donde tu grupo de amigos, familia o trabajo puede:

- Anotarse a la penca.
- Pronosticar el resultado de cada partido del Mundial 2026.
- Ver en todo momento quién va ganando.

---

## 1. Cómo entrar al sistema

Abrí el navegador (Chrome, Firefox, etc.) y entrá a la dirección que te
pasó el organizador de la penca. Por ejemplo:

```
http://localhost:5000          (si lo estás probando en tu propia compu)
http://192.168.1.X:5000        (si el organizador lo compartió en red local)
```

Vas a ver la **página principal**, con los próximos partidos y el top 5
de la clasificación.

---

## 2. Cómo registrarte

1. Arriba a la derecha, hacé clic en **"Registrarse"**.
2. Completá:
   - **Nombre completo** — el nombre con el que vas a aparecer en la
     clasificación.
   - **Email** — tiene que ser único, no puede repetirse con otro
     participante.
   - **Contraseña** — mínimo 6 caracteres.
3. Hacé clic en **"Registrarse"**.
4. Te va a aparecer un mensaje de confirmación. Ahora hacé clic en
   **"Iniciá sesión"** dentro del mismo cartel, o cerrá la ventana y
   tocá **"Iniciar sesión"** arriba a la derecha.

> 💡 **Tip:** guardate bien tu email y contraseña, los vas a necesitar
> cada vez que quieras entrar a ingresar un pronóstico.

---

## 3. Cómo iniciar sesión

1. Hacé clic en **"Iniciar sesión"** (arriba a la derecha).
2. Ingresá tu email y contraseña.
3. Hacé clic en **"Entrar"**.

Vas a ver tu nombre arriba a la derecha, donde antes decía "Iniciar
sesión" — eso confirma que entraste correctamente.

---

## 4. Cómo pronosticar un partido

1. Hacé clic en la pestaña **"Pronósticos"** (arriba en el menú).
2. Vas a ver los partidos organizados por grupo (Grupo A, Grupo B,
   etc.).
3. Por defecto se muestran los partidos en los que **todavía no
   pronosticaste** (pestaña "Sin pronosticar"). También podés ver:
   - **"Todos los partidos"** — el calendario completo.
   - **"Mis pronósticos"** — solo los que ya pronosticaste.
4. En cada partido vas a ver dos casilleros numéricos, uno para cada
   equipo. Escribí el marcador que pronosticás. Por ejemplo, si crees
   que México le gana 2 a 1 a Ecuador, poné `2` en el casillero de
   México y `1` en el de Ecuador.
5. Hacé clic en **"Confirmar"**.
6. Te va a aparecer un mensaje verde: *"✓ Pronóstico guardado: 2 - 1"*.

Podés usar el filtro de **Grupo** (arriba) para ver solo los partidos
de un grupo en particular.

> ⚠️ **Importante:** solo podés pronosticar partidos que **todavía no
> empezaron**. Una vez que el administrador ingresa el resultado real,
> tu pronóstico queda fijo y no se puede modificar.

### ¿Puedo cambiar un pronóstico ya hecho?

Sí, mientras el partido no haya comenzado. Volvé a la pestaña
**"Todos los partidos"** o **"Mis pronósticos"**, cambiá los números y
tocá **"Actualizar"**.

---

## 5. Dónde se cuentan los resultados de los partidos

Esta es la parte que le corresponde al **administrador de la penca**
(la persona que organiza el grupo).

1. El administrador entra con su cuenta de administrador.
2. Va a la dirección `/admin.html` (por ejemplo:
   `http://localhost:5000/admin.html`).
3. En el panel **"Ingresar resultado de partido"**:
   - Elige el partido en el menú desplegable.
   - Escribe el marcador real (cuántos goles hizo cada equipo).
   - Hace clic en **"Guardar resultado y calcular puntajes"**.
4. El sistema automáticamente:
   - Marca el partido como **finalizado**.
   - Calcula los puntos de **todos** los participantes que
     pronosticaron ese partido.
   - Actualiza la tabla de clasificación.

> 🔑 **Cuenta de administrador por defecto:**
> - Email: `admin@penca.com`
> - Contraseña: `admin123`
>
> Se recomienda cambiar esta contraseña antes de compartir el sistema
> con el grupo.

---

## 6. Dónde se muestran los resultados y quién va ganando

### Página de Clasificación

Hacé clic en **"Clasificación"** en el menú superior. Ahí vas a ver:

- **Podio** con el 1°, 2° y 3° puesto destacados con medallas.
- **Tabla completa** con todos los participantes, ordenados de mayor a
  menor puntaje, mostrando:
  | Columna | Significado |
  |---|---|
  | Pos | Posición en el ranking |
  | Participante | Nombre del jugador |
  | Pts | Puntos totales acumulados |
  | Exactos | Cantidad de pronósticos con resultado exacto (3 pts c/u) |
  | Dif. | Cantidad de aciertos por diferencia de gol (2 pts c/u) |
  | Ganad. | Cantidad de aciertos de ganador/empate (1 pt c/u) |
  | PJ | Partidos jugados (con resultado cargado) |
  | % Acierto | Porcentaje de pronósticos que sumaron puntos |

La tabla se actualiza sola cada 30 segundos — no hace falta recargar la
página.

Podés usar el buscador arriba de la tabla para encontrar a un
participante por nombre.

### Página principal

En la portada (`index.html`) también aparece un resumen rápido:
cantidad de participantes, cantidad de pronósticos cargados, partidos
jugados, y quién es el líder actual.

---

## 7. Sistema de puntuación — cómo se calculan los puntos

| Si tu pronóstico... | Puntos |
|---|---|
| Coincide exactamente con el resultado real (ej: pronosticaste 2-1 y terminó 2-1) | **3 puntos** |
| Tiene la diferencia de gol correcta, pero no el marcador exacto (ej: pronosticaste 3-1 y terminó 2-0; ambos son "gana el local por 2") | **2 puntos** |
| Acierta solo quién gana o que hay empate, sin la diferencia exacta | **1 punto** |
| No acierta ni el ganador | **0 puntos** |

**Ejemplo práctico:**

> El partido real terminó **Argentina 2 — Perú 0**.
>
> - Pronosticaste **2 - 0** → 3 puntos (exacto).
> - Pronosticaste **3 - 1** → 2 puntos (la diferencia es +2 en ambos casos).
> - Pronosticaste **1 - 0** → 1 punto (acertaste que gana Argentina, pero no la diferencia).
> - Pronosticaste **1 - 1** → 0 puntos (pronosticaste empate y no lo fue).

---

## 8. Preguntas frecuentes

**¿Qué pasa si me olvido de pronosticar antes de que empiece el partido?**
Ya no vas a poder ingresar tu pronóstico para ese partido. Vas a sumar
0 puntos en ese partido, pero podés seguir pronosticando los demás.

**¿Puedo ver los pronósticos de otros participantes?**
No. Cada participante solo ve sus propios pronósticos hasta que el
partido finaliza. Una vez finalizado, en "Mis pronósticos" vas a ver tu
predicción junto al resultado real y los puntos que ganaste.

**¿Quién puede ingresar los resultados reales?**
Solo la cuenta de administrador (ver sección 5).

**Me equivoqué de contraseña al registrarme, ¿qué hago?**
Por ahora no hay recuperación de contraseña automática — contactate
con el administrador de la penca para que verifique tu cuenta en la
base de datos.

**¿Funciona desde el celular?**
Sí, la interfaz se adapta a pantallas chicas. Solo necesitás un
navegador y conexión a la dirección donde está corriendo el sistema.

---

## 9. Resumen visual del flujo

```
 PARTICIPANTE                          ADMINISTRADOR
 ─────────────                         ──────────────
 1. Se registra
 2. Inicia sesión
 3. Pronostica partidos
    (antes de que empiecen)
                                       4. Ingresa el resultado real
                                          cuando termina el partido
                                              │
                                              ▼
                                       5. El sistema calcula
                                          los puntos automáticamente
                                              │
                                              ▼
 6. Consulta la Clasificación  <──────────────┘
    y ve su posición actualizada
```

---

¿Tenés dudas que no están en este manual? Consultá con el equipo de
desarrollo: Celina Peruchena, Juliana De León, Lautaro Ferraro y
Benjamín Olivaro.
