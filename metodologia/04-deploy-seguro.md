# Deploy seguro

## Pasos

1. **OK humano para producción.** Hay usuarios reales detrás, y un deploy roto los deja sin servicio.
2. **Primero el entorno de pruebas,** si existe.
3. **Comprobar que el servidor tiene la versión que se modificó,** por ejemplo comparando el md5. Si alguien desplegó mientras tanto, se vuelve a traer y se mezcla, nunca se pisa.
4. **Backup de cada archivo** antes de cambiarlo:

   ```bash
   cp -p archivo archivo.bak-<tema>-AAAAMMDD
   ```
5. **Prueba en seco** cuando el sistema lo permite: sobre una copia en `/tmp`, con un modo que no mande avisos ni escriba datos reales. La copia se borra al terminar.
6. **Subir y verificar:**

   ```bash
   nginx -t                                                    # si se tocó nginx
   curl -s -o /dev/null -w '%{http_code}\n' https://<dominio>/  # smoke test
   ```

   Revisar los logs y, donde hay login, que un usuario o token falso reciba 401.
7. **Informar qué quedó en vivo** y cómo volver atrás.

## Reglas

- **Un OK no se extiende.** "Subilo si está en verde" cubre ese cambio, no trabajo futuro.
- **Gastar dinero pide un OK aparte,** con estimación y tope. Un agente sin tope puede consumir el saldo de una API y dejar un servicio sin responder.
- **Secretos fuera del repo y fuera del chat.** Se dice dónde viven (un archivo con permisos 600, el `.env` del servidor), nunca su valor. Tampoco se aprueban comandos con un secreto escrito en la línea, porque quedan guardados.
- **Detener solo los procesos propios, por su PID,** nunca por nombre.
- **Si hay duda en un servidor, no tocar y avisar.**
