------------------------------------------------------------------------------------------------------------------------------------------------------------------
Integrantes
- FONNEGRA YEPES CHRISTIAN ALONSO
- VASQUEZ SEPULVEDA SERGIO ANDRES
- 
- 

Total Puntos ( 40 / 54 puntos)
Nota: 3.7037037037

Observaciones:
- La clave foránea entre preferencias y usuarios está mal ubicada, la preferencia debe estar asociada a un usuario y por ende debería tener el usuario_id, no viceversa. Un set de preferencias corresponden a un usuario.
- A simple vista creería que la tabla cuentas sobra y que la columna saldo podría ir en la tabla usuarios.
-

1, EDR ( 20 / 22 puntos)
  1.1 Usuarios ( 4 / 4)
    - El diseño para el almacenamiento de usuarios es lógico? SI
    - Se pueden guardar las preferencias de cada usuario? SI
    - Se pueden almacenar los límites para cada usuario? SI
    - Hay posibilidad de guardar la contraseña de cada usuario? SI
  1.2 Límites y Bloqueos ( 1 / 2)
    - Se guardan las fechas de modificación de los límites? NO
    - Hay manejo de constraints y valores nulos? SI
  1.3 Apuestas ( 5 / 5)
    - Los partidos se pueden guardar lógicamente? SI
    - Para cada partido existe la posibilidad de guardar las cuotas? SI
    - Las apuestas están asociadas a los usuarios? SI
    - Las apuestas tienen estado? SI
    - Las apuestas tienen las cuotas y los valores que se apostaron? SI
  1.4 Depósitos ( 3 / 3)
    - Se pueden guardar los valores mínimos y máximos para cada método de apuesta? SI
    - Hay estados para los depósitos? SI
    - Se maneja el saldo disponible para apostar de cada usuario? SI
  1.5 Retiros ( 3 / 3)
    - Se guardan los timestamps y fechas? SI
    - Se guarda la columna para verificar si el cliente cumple con los requisitos? SI
    - Se soporta y se controla la subida de documentos exigidos para cada usuario? SI
  1.6 Auditoría ( 1 / 1) 
    - La tabla está creada en el tablespace correspondiente? SI
  1.7 Se soporta el SOFT deletion? SI
  1.8 Hay manejo de CHECKS? SI
  1.9 Las claves foráneas tienen sentido? SI
  1.10 Las tablas soportan secuencias o IDENTITY columns? SI
2. Tablespaces ( 3 / 3 puntos)
  - Tablespace BET_ITM: SI
  - Tablespace Bigfile: SI
  - Tablespace UNDO: SI
3. Perfiles ( 1 / 1 punto)
  - Están los 7 perfiles creados? SI
4. Roles y privilegios ( 3 / 3 puntos)
  - Se explica cuál es el propósito del rol PUBLIC: SI
  - Se explican las diferencias entre las 3 vistoas: SI
  - Se explican las diferencias entre las categorías de privilegios: SI
5. Usuarios ( 3 / 3 puntos)
  - Hay 10 usuarios creados? SI
  - Se usan todos los perfiles? SI
  - Los usuarios se pueden loguear? SI
6. Scripts de creación de tablas ( 4 / 4 puntos)
  - Usan el usuario correcto para la creación de objetos? SI
  - Hay presencia de constraints? SI
  - Hay presencia de claves primarias? SI
  - Hay presencia de claves foráneas? SI
7. Backups ( 1 / 1 punto)
  - Captura de pantalla de RMAN presente? SI
8. Data ( 0 / 7 puntos)
  - Los archivos CSV están creados? NO
  - Hay 500 usuarios: NO
  - Los usuarios tienen límites de depósitos: NO
  - Hay 100 partidos: NO
  - Los partidos tienen cuotas: NO
  - Hay apuestas? NO
  - Hay depósitos para los usuarios: NO
9. Artículos ( 4 / 5 puntos)
  - Redis: SI
  - Rappi: NO
  - Bases de datos multi modelos: SI
  - Normalización: SI
  - Procedimientos almacenados: SI
10. Video ( 1 / 5 puntos)
  - La duración del video es la solicitada? NO
  - Hablan todos los integrantes? NO
  - En el repositorio todos los integrantes tienen al menos un commit: SI
  - Explican el diseño y hay ejecución de comandos? NO
  - La calidad del audio y de video es adecuada? NO

------------------------------------------------------------------------------------------------------------------------------------------------------------------