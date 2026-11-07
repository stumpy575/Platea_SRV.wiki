Hemos creado una base de datos SQLite para gestionar los eventos, recintos, zonas, asientos, tipos de entrada, compras y reservas de Altea.

Diagrama de la BD

<img width="1447" height="1087" alt="Diagrama ER de gestión de eventos y entradas" src="https://github.com/user-attachments/assets/748f92a9-603f-456e-8b41-88c6abdd71a3" />

La base de datos está formada por 7 tablas relacionadas entre sí.

**Asientos y reservas**

Las zonas numeradas se organizan en filas y asientos, mientras que las zonas generales se controlan por aforo.

Las reservas se guardarán en la tabla ENTRADAS, evitando que un mismo asiento se pueda reservar o vender dos veces para el mismo evento.

También guardamos el precio de cada entrada en el momento de la compra, para que no cambie si posteriormente se modifica su precio.

**Implementación**

Hemos creado el archivo schema.sql con las tablas y sus relaciones, y generado la base de datos altea.db con SQLite.

Hemos comprobado que las 7 tablas se crean correctamente.