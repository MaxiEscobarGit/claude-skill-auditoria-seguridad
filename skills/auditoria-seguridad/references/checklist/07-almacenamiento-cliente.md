# 07 · Almacenamiento seguro en clientes y móvil

Todo el bloque es N/A si el proyecto no tiene cliente (web o móvil).

### CLI-1 · Tokens y credenciales en almacenamiento seguro
- **Revisar:** en móvil, tokens y credenciales en Keychain/Keystore (secure storage), nunca en AsyncStorage,
  SharedPreferences, UserDefaults, SQLite o archivos planos. En web, tokens de sesión en cookies `HttpOnly`
  o en memoria; no en `localStorage`/`sessionStorage`.
- **Por qué:** el almacenamiento plano lo lee cualquier proceso con acceso al dispositivo, un backup o un XSS.
- **Cómo se ve:** `AsyncStorage.setItem('token', …)`, `localStorage.setItem('jwt', …)`.
- **OWASP:** MASVS-STORAGE-1 · ASVS 14.3.3

### CLI-2 · Sin secretos dentro del bundle
- **Revisar:** el código del cliente (JS, APK/IPA, variables `EXPO_PUBLIC_*`, `NEXT_PUBLIC_*`, `VITE_*`,
  `REACT_APP_*`) no contiene claves privadas ni de APIs pagas; esas llamadas pasan por el backend.
- **Por qué:** todo lo que viaja en el cliente es público: se extrae en minutos.
- **Cómo se ve:** `EXPO_PUBLIC_OPENAI_KEY`, una clave de Stripe `sk_` en el frontend, `google-services.json` con claves de servidor.
- **OWASP:** MASVS-CRYPTO-2, MASVS-STORAGE-1 · ASVS 13.3.1

### CLI-3 · Sin fugas locales
- **Revisar:** logout y borrado de cuenta limpian tokens y caches; no hay datos sensibles en logs, capturas del
  switcher de apps, portapapeles, notificaciones ni backups automáticos.
- **Por qué:** el dispositivo se pierde, se comparte o se respalda en la nube.
- **Cómo se ve:** logout que solo navega al login; `android:allowBackup="true"` con datos sensibles en archivos.
- **OWASP:** MASVS-STORAGE-2, MASVS-PLATFORM-3 · ASVS 14.3.1

### CLI-4 · WebViews y deep links
- **Revisar:** WebViews con JavaScript solo si hace falta, `originWhitelist` acotada, sin puentes JS→nativo abiertos;
  deep links y universal links validan parámetros y no ejecutan acciones sensibles sin confirmación.
- **Por qué:** un deep link es input no confiable que entra por la puerta de atrás.
- **Cómo se ve:** `<WebView source={{ uri: params.url }} />`, `originWhitelist={['*']}`, deep link que confirma un pago.
- **OWASP:** MASVS-PLATFORM-1, MASVS-PLATFORM-2, MASVS-CODE-4

### CLI-5 · Permisos mínimos del sistema operativo
- **Revisar:** el manifest/Info.plist pide solo los permisos que la app usa, con textos de justificación claros.
- **Por qué:** cada permiso extra amplía lo que se filtra si la app se compromete y lo que el usuario tiene que aceptar.
- **Cómo se ve:** permisos de ubicación, contactos o cámara que ninguna pantalla usa (a veces los agrega una librería).
- **OWASP:** MASVS-PRIVACY-1

### CLI-6 · Autenticación local bien hecha
- **Revisar:** si hay biometría o PIN, desbloquea una clave del Keystore/Keychain (auth atada a criptografía), no
  un booleano en JS; operaciones sensibles piden reautenticación.
- **Por qué:** un `if (biometricOk)` se salta con un hook en runtime.
- **Cómo se ve:** `authenticateAsync()` y después leer el token de un storage que no requiere biometría.
- **OWASP:** MASVS-AUTH-2, MASVS-AUTH-3 · N/A si no hay auth local

### CLI-7 · Actualizaciones y plataforma mínima
- **Revisar:** las actualizaciones OTA (si hay) van firmadas y por HTTPS; existe forma de forzar una versión mínima;
  `minSdkVersion`/deployment target no soportan sistemas sin parches.
- **Por qué:** sin firma, un canal de updates es un canal de distribución de malware.
- **Cómo se ve:** OTA sin code signing, `minSdkVersion 21` sin motivo.
- **OWASP:** MASVS-CODE-1, MASVS-CODE-2
