# Actividad — OOP + Estructuras de Datos · C#

| Campo | Dato |
|---|---|
| Nombre | Hiram Ordaz |
| Grupo | 1 Sistem of a down |
| Materia | estructura de datos |
| Fecha | 2026-06-06 |

## Puntaje opción múltiple
**11 / 12** (92%)

## Etapa 01 — Calentamiento

**1. Después de ejecutar las líneas A, B, C y D ¿cuántos elementos tiene la pila?**
Respuesta: 4 — ✔ Correcto

**2. ¿Qué imprime la línea E? (historial.Peek())**
Respuesta: Jugo naranja — ✔ Correcto

**3. ¿Cuántos elementos quedan en la pila después de la línea F? (historial.Pop())**
Respuesta: 3 — ✔ Correcto

**4. ¿Qué imprime la línea G? (historial.Count)**
Respuesta: 3 — ✔ Correcto

**5. ¿Qué imprime la línea H? (historial.Peek() después del Pop)**
Respuesta: Torta de jamón — ✔ Correcto

**6. Si declaras Stack<string> y llamas Push(42), ¿qué ocurre?**
Respuesta: Error de compilación — Stack<string> solo acepta textos — ✔ Correcto

## Etapa 02 — Stack en vivo

**1. Tienes una pila con: Torta (tope) → Agua → Tacos (fondo). Llamas Pop() dos veces. ¿Qué queda en la pila?**
Respuesta: Solo Tacos — ✔ Correcto

**2. ¿En qué orden imprime el foreach una pila con: A (tope) → B → C (fondo)?**
Respuesta: B, A, C — ✖ Incorrecto

**3. ¿Cuál es la DIFERENCIA real entre Peek() y Pop()?**
Respuesta: Peek() mira el tope sin quitarlo; Pop() lo quita y lo devuelve — ✔ Correcto

**4. ¿Qué error lanza C# si llamas Pop() en una pila vacía?**
Respuesta: InvalidOperationException — ✔ Correcto

**5. ¿Por qué Stack<T> es la estructura ideal para implementar Ctrl+Z?**
Respuesta: Porque siempre expone el último elemento agregado — LIFO coincide con 'deshacer lo más reciente' — ✔ Correcto

**6. ¿Cuál de estas declaraciones es correcta para una pila de números enteros?**
Respuesta: Stack<int> pila = new Stack<int>(); — ✔ Correcto

## Etapa 03 — Bugs

**Bug #1:**
utilizo pop en vez de peek

**Bug #2:**
utilizo string en vez de int

**Bug #3:**
le dara error por que la pila ya esta vacia

## Etapa 04 — Diseño

**Reto elegido:** 🎵 App de música — Lista de reproducción LIFO

**Solución:**
using System;
using System.Collections.Generic;

class Spotify
{
    static void Main()
    {
        Stack<string> historialReproduccion = new Stack<string>();
       
        historialReproduccion.Push("el ansiosos");
        historialReproduccion.Push("el viejo");
        historialReproduccion.Push("dora la exploradora"); 
        
        Console.WriteLine($"Canciones en cola": historialReproduccion);

        Console.WriteLine("Reproduciendo música");
        
    }
}

"dora la exploradora" esta en el tope


**Reflexión:**
por que es como las charolas
