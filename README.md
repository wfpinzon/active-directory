# 👥 Resolución de Conflictos con Active Directory y Perfiles Corruptos

### 1. Síntomas Comunes
* **Caso A:** Error *"La relación de confianza entre esta estación de trabajo y el dominio principal falló"* al iniciar sesión.
* **Caso B:** Error *"No se puede iniciar sesión con tu cuenta"* y Windows carga un perfil temporal vacío (`TEMP`).

### 2. Solución para Relación de Confianza Fallida (Dominio)

No es necesario formatear. Sigue estos pasos usando una cuenta de Administrador Local:
1. Desconecta el cable de red (para evitar bloqueos).
2. Inicia sesión con la cuenta de administrador local del equipo.
3. Abre **PowerShell como Administrador** y ejecuta el comando de reparación de canal seguro:
   ```powershell
   Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
   ```
4. Introduce las credenciales de un administrador del dominio cuando se te solicite.
5. Reinicia el equipo y conecta la red.

### 3. Solución para Perfiles Corruptos en Windows

Para reconstruir el perfil de un usuario sin perder su información:
1. Inicia sesión con una cuenta de soporte/administrador diferente a la afectada.
2. Navega a `C:\Users\` y renombra la carpeta del usuario afectado (ej. de `juan.perez` a `juan.perez.old`).
3. Abre el Editor del Registro (`regedit`) y navega a:
   `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`
4. Busca la carpeta SID que termine en `.bak` correspondiente al usuario.
5. **Elimina** la clave del registro correspondiente a ese usuario (o elimina la versión normal y quita el `.bak` a la otra, según el estado). *Recomendación Nivel 2: Eliminar la clave para que Windows cree un perfil limpio desde cero.*
6. Cierra sesión e inicia con la cuenta del usuario. Se creará un perfil nuevo.
7. Migra los archivos importantes desde `juan.perez.old` al nuevo perfil creado.
