# 🏘️ Sistema de Loteo - Country

Ejercicio de programación orientada a objetos en C++ desarrollado para la materia **Programación II** de la Tecnicatura en Programación.

## 📋 Descripción

Simula la venta de lotes en un country. El sistema maneja un catálogo de 500 lotes con códigos y precios generados aleatoriamente, y registra qué inversor compró cada lote.

El proyecto incluye dos funciones principales desarrolladas sobre la misma estructura:

- **`MASCARO`**: encuentra el lote más caro y determina si fue vendido o no, y a quién.
- **`MASGASTO`**: determina qué inversor invirtió más dinero en total en la compra de lotes.

## 🗂️ Estructura de datos

El programa utiliza una **estructura guirnalda** combinada con una lista de catálogo:

```
LOTEO (catálogo)
  └── TERRENO → TERRENO → TERRENO → NULL
        (código, precio)

COUNTRY (ventas)
  └── INVERSOR → INVERSOR → NULL
          └── LOTE → LOTE → NULL
               (código del terreno comprado)
```

- `LOTEO / TERRENO`: lista con todos los lotes disponibles y sus precios.
- `COUNTRY / INVERSOR`: guirnalda donde cada inversor tiene su propia lista de lotes comprados.
- `LOTE`: nodo secundario que referencia un terreno mediante su código.

## ⚙️ Conceptos aplicados

- Programación Orientada a Objetos (clases, constructores)
- Listas enlazadas simples
- Estructura guirnalda (lista de listas)
- Búsqueda cruzada entre dos estructuras independientes
- Memoria dinámica con `new`
- Punteros y manejo de strings en C

## 📁 Archivos

| Archivo | Contenido |
|---------|-----------|
| `mascaro.cpp` | Función para encontrar el lote más caro y su propietario |
| `masgasto.cpp` | Función para encontrar el inversor con mayor gasto total |

## 🛠️ Compilación

```bash
# Para mascaro:
g++ mascaro.cpp -o mascaro
./mascaro

# Para masgasto:
g++ masgasto.cpp -o masgasto
./masgasto
```

> Requiere compilador g++ con soporte C++11 o superior.

## 📚 Materia

**Programación II** — Tecnicatura en Programación  
Temas: listas enlazadas, guirnaldas, búsqueda cruzada entre estructuras, OOP en C++
