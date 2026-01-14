##  Jean Pierre Mora 

## Preguntas Conceptuales

### 1. ¿Qué vulnerabilidades de seguridad previenen las cookies HTTP-only que localStorage no puede prevenir?

Las cookies **HTTP-only** evitan que el token de autenticación sea accesible desde JavaScript.  
Esto protege contra ataques **XSS (Cross-Site Scripting)**, donde un atacante inyecta código malicioso para robar datos.

En cambio, los tokens almacenados en **localStorage** pueden ser leídos fácilmente con JavaScript, por lo que si ocurre un XSS, el atacante puede robar el token y hacerse pasar por el usuario.

**Analogía:**  
Guardar un token en `localStorage` es como dejar las llaves de tu casa sobre la mesa cerca de la ventana: cualquiera que logre asomarse puede tomarlas.  
Usar cookies HTTP-only es como guardar esas llaves en una caja fuerte que solo el dueño (el servidor) puede abrir.

---

### 2. ¿Por qué es importante el atributo `sameSite: 'strict'` en las cookies?

El atributo `sameSite: 'strict'` evita que la cookie se envíe en peticiones hechas desde otros sitios web.  
Esto protege contra ataques **CSRF (Cross-Site Request Forgery)**.

**¿Qué es un ataque CSRF?**  
Es cuando un atacante engaña al navegador del usuario para que haga una petición a un sitio legítimo donde ya tiene sesión activa, sin que el usuario lo sepa.

**Analogía:**  
Es como si alguien enviara una carta falsa al banco con tu firma ya incluida.  
El banco cree que eres tú porque la firma es válida, aunque tú nunca enviaste la carta.

**Cómo lo previene `sameSite: 'strict'`:**  
El navegador solo envía la cookie si la petición viene del mismo sitio, evitando solicitudes externas maliciosas.

---

### 3. ¿En qué escenarios NO sería recomendable usar cookies para autenticación?

No es recomendable usar cookies cuando:

- Se construyen APIs públicas que serán consumidas por múltiples clientes externos.
- Se desarrollan apps móviles nativas (Android / iOS), donde el manejo de cookies es limitado.
- Se trabaja con microservicios distribuidos en múltiples dominios.
- Se requiere compatibilidad con navegadores que bloquean cookies de terceros.

En estos casos, suele ser más práctico usar tokens en headers (`Authorization: Bearer`).

---

## Preguntas Técnicas

### 4. ¿Qué pasa si olvidas `credentials: 'include'` en fetch?

Si se elimina `credentials: 'include'`:
- El navegador NO envía las cookies al backend.
- El servidor responde con `401 Unauthorized`.
- El usuario es redirigido al login aunque esté autenticado.

**Comportamiento observado:**  
Después del login, al refrescar la página, la sesión se pierde porque el backend no recibe el token.

---

### 5. ¿Por qué necesitamos `credentials: true` en CORS?

Porque el navegador, por seguridad, **bloquea cookies en peticiones cross-origin** por defecto.

La política de seguridad involucrada es la **Same-Origin Policy**, que evita que sitios diferentes compartan información sensible.

`credentials: true` indica explícitamente que el backend confía en enviar y recibir cookies desde otro origen.

---

### 6. ¿Cómo afecta usar cookies con frontend y backend en dominios distintos?

Cuando frontend y backend están en dominios diferentes:
- Las cookies se consideran **cookies de terceros**.
- Muchos navegadores las bloquean por defecto.
- Se requiere configurar `sameSite=None` y `secure=true`.

Esto complica la arquitectura y puede generar problemas de compatibilidad, especialmente en Safari y navegadores móviles.

---

## Casos Prácticos

### 7. Implementar “Recordarme”

#### ¿Cómo modificar `maxAge`?
res.cookie('token', token, {
  httpOnly: true,
  maxAge: 30 * 24 * 60 * 60 * 1000 // 30 días
});

Consideraciones de seguridad:

- Usar tokens de larga duración solo si es necesario.
- Implementar rotación de tokens.
- Invalidar tokens al cerrar sesión.
- Limitar acciones sensibles sin reautenticación.

---
### 8. Manejo elegante de expiración del token (UX)

- Mostrar un mensaje: “Tu sesión ha expirado”.
- Redirigir automáticamente al login.
- Guardar la ruta actual antes de redirigir.

Ejemplo:

navigate('/login', { state: { from: location.pathname } });

Después del login, se devuelve al usuario a donde estaba.

---
### 9. Error: Cannot set headers after they are sent

Posibles causas:

- Llamar res.json() y luego res.cookie().
- Enviar dos respuestas en la misma ruta.
- Falta de return después de un res.status().

Orden correcto:

res.cookie('token', token);
res.json({ message: 'OK' });
---
### 10. Las cookies no se guardan en el navegador

Posibles causas y verificación:

❌ Falta credentials: 'include'
- Verificar en fetch.

❌ CORS mal configurado
- Revisar credentials: true y origin.

❌ secure: true en HTTP
- Probar en HTTPS o cambiar a false en desarrollo.

---
### 11. Comparación: localStorage vs Cookies
- Criterio	localStorage	Cookies HTTP-only
- Acceso JS	Sí	No
- Protección XSS	❌	✅
- Protección CSRF	❌	✅
- Uso en APIs	Fácil	Más complejo
- Seguridad	Media	Alta

Casos de uso:
- localStorage: tokens temporales, apps simples, prototipos.
- Cookies: autenticación real, producción, apps seguras.
---

### 12. Estrategia de migración en producción

Ejemplo: Migrar de localStorage a cookies.

Estrategia:
- Aceptar ambos métodos temporalmente.
- Emitir cookie al hacer login.
- Mantener token antiguo hasta expirar.
- Eliminar soporte a localStorage progresivamente.

Rollback:
- Mantener lógica antigua activa.
- Feature flag para desactivar cookies.
- Logs y monitoreo de errores de autenticación.
---