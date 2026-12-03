# Cerrar la base — pasos para Emanuel

La página guarda CVs con nombre, teléfono y mail de candidatos reales. Hoy esa
base está **abierta**: cualquiera con el link puede bajársela entera.

Son dos pasos en la consola de Firebase. Diez minutos, una sola vez.

---

## Paso 1 — Activar el ingreso con Google

1. Entrá a https://console.firebase.google.com/project/talent-kinesio/authentication/providers
2. Tocá **Comenzar** (si es la primera vez).
3. En la lista de proveedores elegí **Google** → **Habilitar** → elegí tu correo
   como "Correo de asistencia" → **Guardar**.
4. Andá a la solapa **Settings** → **Authorized domains** y confirmá que esté
   `emanuellezcanolic-oss.github.io`. Si no está, agregalo con **Add domain**.

Con esto la página ya te pide entrar con Google.

---

## Paso 2 — Cerrar las reglas de la base

1. Entrá a https://console.firebase.google.com/project/talent-kinesio/firestore/rules
2. Borrá todo lo que haya y pegá esto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Correos del equipo de MOVE que pueden usar la página.
    // Para sumar a alguien, agregá su correo a esta lista y tocá Publicar.
    function delEquipo() {
      return request.auth != null && request.auth.token.email in [
        'emanuellezcano.lic@gmail.com'
      ];
    }

    match /candidates/{id} { allow read, write: if delEquipo(); }
    match /config/{doc}    { allow read, write: if delEquipo(); }
    match /{document=**}   { allow read, write: if false; }
  }
}
```

3. Tocá **Publicar**.

> **Importante:** agregá los correos del resto del equipo a la lista de arriba
> ANTES de publicar, o van a quedar afuera. Son los correos de Google (Gmail)
> con los que entran a la página.

---

## Cómo saber que quedó bien

1. Recargá la página: tiene que pedirte entrar con Google.
2. Entrá con tu cuenta: tenés que ver los candidatos y, abajo del menú, tu
   nombre con un botón **Salir**.
3. El cartel rojo de "la base está abierta" tiene que desaparecer.
4. Abrí la página en una ventana de incógnito sin iniciar sesión: no tiene que
   mostrar ningún candidato.
5. Menú **🩺 Diagnóstico** → **Revisar ahora**: todo en verde.

## Si algo sale mal

- **"Falta autorizar este dominio"** → Paso 1, punto 4.
- **"Tu cuenta no tiene permiso"** → falta ese correo en la lista del Paso 2.
- **Quedaste afuera vos mismo** → volvé a las reglas, agregá tu correo, Publicar.
  Las reglas se cambian siempre desde la consola, nunca desde la página.

## Qué cambia para el equipo

- Cada uno entra con su cuenta de Google. No hay contraseña nueva que recordar.
- La sesión queda abierta en ese navegador; no hay que entrar cada vez.
- La clave de la IA ya no está en el código: vive en la base, que ahora está
  protegida.
