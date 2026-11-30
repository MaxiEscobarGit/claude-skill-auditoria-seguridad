# Pack: Expo / React Native

**Se activa con:** `package.json` con `expo` o `react-native`; `app.json` / `app.config.{js,ts}`, `eas.json`.
**Herramientas:** `npm audit`, `npx expo-doctor` (sin instalar nada global: `npx --yes`). Para builds nativos
ya generados, `android/` e `ios/`.

## Archivos clave
- Configuración: `app.json` / `app.config.*` (permisos, `updates`, `runtimeVersion`, plugins), `eas.json`
  (perfiles y variables por build), `.env*` con `EXPO_PUBLIC_*`.
- Red y sesión: el cliente HTTP (`api.ts`, `client.ts`, interceptores de axios/fetch), contexto de auth.
- Nativo (si existe): `android/app/src/main/AndroidManifest.xml`, `android/app/src/main/res/xml/network_security_config.xml`,
  `ios/*/Info.plist`.

## Comandos por punto

```bash
M=(':!**/node_modules/**' ':!**/android/**' ':!**/ios/**')
# SEC-1 / CLI-2 secretos en el bundle y en la config de build
git grep -nE 'EXPO_PUBLIC_[A-Z_]+' -- "${M[@]}" | grep -iE 'secret|private|key|token|password' | cut -d: -f1,2
grep -nE '"env"|"[A-Z_]*(KEY|SECRET|TOKEN)[A-Z_]*"' eas.json app.json 2>/dev/null | cut -d: -f1,2
git ls-files | grep -E 'google-services\.json|GoogleService-Info\.plist|\.keystore$|\.jks$|\.p8$|\.p12$|\.mobileprovision$'
# CLI-1 almacenamiento de tokens
git grep -nE 'AsyncStorage|MMKV|localStorage|expo-secure-store|SecureStore\.|react-native-keychain' -- "${M[@]}"
git grep -nE 'SecureStore\.setItemAsync|keychainAccessible|requireAuthentication' -- "${M[@]}"
# CLI-3 logout y fugas
git grep -nE 'logout|signOut|deleteItemAsync|removeItem|clear\(\)' -- "${M[@]}"
git grep -nE 'Clipboard\.|setStringAsync|preventScreenCapture|usePreventScreenCapture|allowBackup' -- "${M[@]}" app.json
# CLI-4 WebView y deep links
git grep -nE 'react-native-webview|<WebView|originWhitelist|javaScriptEnabled|onMessage|injectedJavaScript' -- "${M[@]}"
git grep -nE 'Linking\.(addEventListener|getInitialURL|openURL)|useURL|"scheme"|intentFilters|associatedDomains' -- "${M[@]}" app.json
# CLI-5 permisos
grep -nE '"permissions"|NSCameraUsage|NSLocation|NSContacts|NSPhotoLibrary|NSMicrophone|blockedPermissions' app.json app.config.* 2>/dev/null
grep -n 'uses-permission' android/app/src/main/AndroidManifest.xml 2>/dev/null
# CLI-6 biometría
git grep -nE 'expo-local-authentication|authenticateAsync|react-native-biometrics' -- "${M[@]}"
# CLI-7 OTA y plataforma mínima
grep -nE '"updates"|codeSigningCertificate|codeSigningMetadata|runtimeVersion|minSdkVersion|deploymentTarget' app.json app.config.* eas.json 2>/dev/null
# RED-1 cleartext
git grep -nE 'http://' -- "${M[@]}" ':!*.md' | grep -vE 'localhost|127\.0\.0\.1|10\.0\.2\.2|w3\.org|xmlns' | cut -d: -f1,2
grep -nE 'usesCleartextTraffic|cleartextTrafficPermitted|NSAllowsArbitraryLoads' app.json app.config.* android/app/src/main/AndroidManifest.xml ios/*/Info.plist 2>/dev/null
# RED-4 / RED-7 TLS y pinning
git grep -nE 'rejectUnauthorized|trustAll|ssl-pinning|react-native-ssl-public-key-pinning|pinning' -- "${M[@]}"
# LOG-3 logs en el cliente
git grep -nE 'console\.(log|info|warn|error|debug)' -- "${M[@]}" | grep -iE 'token|password|secret|auth|user' | cut -d: -f1,2
git grep -cE 'console\.(log|debug)' -- 'src/**' 'app/**' 2>/dev/null
# IN-1 / IN-5 validación de respuestas del backend
git grep -nE 'zod|yup|io-ts|valibot' -- "${M[@]}" package.json | head
# DEP-1 / DEP-2
ls package-lock.json yarn.lock pnpm-lock.yaml bun.lockb 2>/dev/null
npm audit --omit=dev --audit-level=high
npx --yes expo-doctor
```

Qué mirar:
- **CLI-1:** el refresh token (o la sesión de larga vida) en `expo-secure-store`/Keychain; el access token idealmente
  solo en memoria. AsyncStorage está bien para preferencias, no para credenciales.
- **CLI-2:** todo `EXPO_PUBLIC_*` termina en el bundle de JS: tratarlo como público. Las claves de servicios pagos
  (LLMs, mapas con facturación) van detrás del backend.
- **RED-1:** que un build de release no pueda apuntar a `http://` (validación al iniciar o URLs por perfil de EAS).
- **CLI-7:** si `expo-updates` está activo, `codeSigningCertificate` configurado y `runtimeVersion` con política.
- **LOG-3:** en release, `console.*` llega a los logs del dispositivo; quitarlos o envolverlos con `__DEV__`.

Verificación después de arreglar: `npx tsc --noEmit` (si es TypeScript), `npm test` y `npx expo-doctor`.

## Arreglos chicos típicos
- LOG-3: envolver logs de depuración en `if (__DEV__)`.
- CLI-5: sacar permisos que ninguna pantalla usa con `android.blockedPermissions` en `app.json`.
- CLI-3: borrar el token de SecureStore en el logout (`deleteItemAsync`).

## Falsos positivos frecuentes
- `EXPO_PUBLIC_API_URL` y otras URLs públicas: no son secretos.
- Claves restringidas por paquete/bundle id (Firebase client, Maps con restricción): reportar como Info si están restringidas.
- `http://10.0.2.2` o IPs de LAN en configuración de desarrollo.
