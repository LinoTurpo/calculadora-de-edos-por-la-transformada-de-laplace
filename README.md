# Calculadora de EDOs por Transformada de Laplace (C++)

Aplicación de consola desarrollada en **C++ puro** que resuelve Ecuaciones Diferenciales Ordinarias (EDOs) lineales de **orden 1 hasta orden 5**, con coeficientes constantes y forzamiento constante, aplicando la **Transformada de Laplace**.

El proyecto está construido desde cero aplicando Programación Orientada a Objetos (POO) y **sin usar contenedores ni librerías numéricas de la STL** (`<vector>`, `<complex>`, etc.): toda la aritmética de números complejos, el cálculo de raíces y la expansión en fracciones parciales están implementados manualmente.

---

## ¿Qué puede hacer este programa?

* **Resuelve EDOs de orden $1 \le n \le 5$** de la forma:
  $$a_n y^{(n)}(t) + \dots + a_1 y'(t) + a_0 y(t) = A$$
  a partir de sus coeficientes $a_k$, el término constante $A$ y las condiciones iniciales $y(0), y'(0), \dots, y^{(n-1)}(0)$.
* **Muestra la solución analítica $y(t)$** directamente en pantalla (combinando términos exponenciales, senos, cosenos y estado estacionario).
* **Evalúa $y(t)$ en cualquier instante $t$** que el usuario ingrese.
* **Historial de sesión (hasta 20 ecuaciones):** permite listar las EDOs resueltas, evaluar cualquiera de ellas en distintos tiempos o eliminarlas por ID.
* **Casos de prueba integrados:** incluye ejemplos predefinidos (con raíces reales y complejas) para verificar el funcionamiento al instante.
* **Validación de entradas:** controla errores de tipeo (letras en lugar de números, órdenes fuera de rango, coeficientes nulos) sin que el programa se cierre ni entre en bucles infinitos.

---

## Ejemplo rápido de uso

Supongamos que queremos resolver la siguiente EDO de segundo orden con condiciones iniciales nulas:

$$y''(t) + 3y'(t) + 2y(t) = 4, \qquad y(0) = 0, \quad y'(0) = 0$$

1. Ingresas el orden: `2`
2. Ingresas los coeficientes ($a_0, a_1, a_2$): `2`, `3`, `1`
3. Ingresas las condiciones iniciales ($y(0), y'(0)$): `0`, `0`
4. Ingresas el forzamiento constante ($A$): `4`

**Salida en consola:**
```text
y(t) = (-4.0000)exp(-1.0000 t) + (2.0000)exp(-2.0000 t) + (2.0000)
```
Luego puedes ir al menú de **Historial** y evaluar $y(t)$ para cualquier valor de $t$ (por ejemplo, $t = 1 \rightarrow y(1) = 1.2642$).

---

## ¿Cómo funciona por dentro?

El código se organiza en **tres clases principales** usando únicamente `<iostream>` y `<cmath>`:

1. **`Complejo`:** Implementa números complejos ($a + bi$) con sobrecarga de operadores (`+`, `-`, `*`, `/`) y cálculo de módulo.
2. **`Polinomio`:** Almacena el polinomio característico $P(s)$ en un arreglo estático y calcula sus raíces reales y complejas simultáneamente mediante:
   * **Método de Horner:** para evaluar $P(s)$ de forma rápida y estable en $O(n)$.
   * **Método de Durand–Kerner:** para encontrar todas las raíces a la vez (necesario porque para grado 5 no existe fórmula algebraica general).
3. **`SolucionadorEDO`:** Construye el polinomio de condiciones iniciales $Q(s)$, verifica que no existan raíces repetidas, calcula los residuos mediante fracciones parciales y reconstruye la función $y(t)$ en el dominio del tiempo.

---

## Compilación y ejecución

Necesitas cualquier compilador moderno de C++ (como `g++` o `clang++`).

### Linux / macOS
```bash
g++ -std=c++17 -O2 main.cpp -o calculadora_edo
./calculadora_edo
```

### Windows (MinGW / PowerShell)
```bash
g++ -std=c++17 -O2 main.cpp -o calculadora_edo.exe
.\calculadora_edo.exe
```

---

## Limitaciones actuales y próximos pasos

En su versión actual (`v1.0`), el solucionador trabaja con **polos simples** (raíces distintas entre sí) y **forzamiento constante** $A$.

**Mejoras planeadas para futuras versiones:**
- [ ] Soporte para raíces repetidas (multiplicidad $\ge 2$).
- [ ] Forzamientos variables en el tiempo (escalón desplazado, exponenciales $e^{\alpha t}$, senoidales $\sin(\omega t)$ y $\cos(\omega t)$).
- [ ] Exportación de tablas de valores $(t, y(t))$ a archivos `.csv` o `.txt` para graficar.
- [ ] Modularización en archivos de cabecera (`.hpp`) y código fuente (`.cpp`).

---

## Autores y mantenimiento

* **Versión inicial (`v1.0`):** Desarrollada originalmente como proyecto académico para el curso *Fundamentos de Programación* (Facultad de Ciencias — Universidad Nacional de Ingeniería, UNI) por:
  * **Lino Mario Turpo Chipana**
  * **Piero Alonso Oviedo Reyes**
  * **Renzo Sley Peña Príncipe**

* **Desarrollo y mantenimiento continuo:** A partir de la `v1.0`, la evolución, nuevas funcionalidades y mantenimiento de este repositorio continúan de manera individual por **Lino Mario Turpo Chipana**.
