# Juego de cartas coleccionables · API

API REST del juego de cartas coleccionables. Guarda los usuarios, su colección de cartas, el equipo, las gemas y las compras de la tienda.

La interfaz está en [cartas-frontend](https://github.com/Dra825/cartas-frontend).

**Tecnologías:** Node.js · Express · TypeScript · PostgreSQL

## Endpoints principales

| Método | Ruta | Para qué sirve |
|---|---|---|
| POST | `/usuario` | Crear un usuario |
| GET | `/info/:user` | Datos del usuario |
| GET | `/cartas/:user` | Cartas de la colección |
| POST | `/add_card` | Añadir una carta a la colección |
| GET | `/equipo/:user` | Equipo actual |
| POST | `/guardar_equipo` | Guardar el equipo |
| GET | `/bot/:nivel` | Rival automático según el nivel |
| GET | `/cargar_items/:user` | Objetos del usuario |
| POST | `/add_item` | Comprar un objeto en la tienda |
| POST | `/gemas` | Actualizar las gemas |

## Cómo arrancarla

Necesitas Node.js y una base de datos PostgreSQL. La conexión se configura en `src/db-conection.ts`.

```bash
npm install
npm run serve
```

La API escucha en el puerto 3000, o en el que indique la variable `PORT`.

Proyecto individual de 2.º de SMR.
