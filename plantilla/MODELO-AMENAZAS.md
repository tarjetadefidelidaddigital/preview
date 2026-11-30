# Modelo de amenazas (léelo antes de imprimir)

> **v3.2.0 · 28 nov 2026 (preview de ejemplo).** Este documento manda sobre el resto de la documentación. Si aquí dice que algo no está garantizado, no lo está, aunque en otra parte suene bien.

## 1. Decisión de alcance

Este proyecto es una **demo de premio pequeño** (un café, una barra: Panadería Demo). Cumple una promesa muy concreta:

> Tres QRs fijos que enseña el negocio en el local. El negocio no interviene en cada visita. No hay servidor, cuentas, API, nube ni push. IndexedDB del móvil del cliente es la **única fuente de verdad**.

Todo lo que no hace falta para esa promesa se ha quitado: **modo verificado, tokens, PIN, escáner del negocio, lista de clientes, registro de sellos, botón «Enviar estado», panel de configuración y base de datos del negocio**.

El negocio recibe **una sola página privada con los 3 QRs ya generados**, la imprime y la enseña. No guarda configuración ni datos de clientes.

## 2. Qué está garantizado y qué no

| Hecho | Garantía real |
| --- | --- |
| Un sello por día en el mismo móvil | **Convención del móvil**, no regla del local. Lo comprueba la IndexedDB del cliente con el reloj del cliente. |
| «Modo verificado» | **No existe.** No hay firma, no hay servidor y ningún QR lleva una prueba de compra. |
| QR 2 (sello) y QR 3 (premio) | **De confianza.** Contienen JSON en claro. Cualquiera puede copiarlos, editarlos o imprimir otro. Comprueba que vengan del cartel de la tienda. |
| Copia `.json` del cliente | Editable. Quien tenga el archivo puede importar sellos inventados. No cifra ni firma nada. |
| Avisos locales | Avisos del móvil, **no push real**. Sin FCM ni servidor. iOS 16.4+ e instalado en pantalla de inicio. Los temporizadores del Service Worker no son fiables y solo llegan a 7 días; se reprograman al abrir la app. |
| Primera instalación | **Necesita internet una vez** para descargar el Service Worker y los 19 recursos. Después funciona en modo avión. |
| PIN | **Eliminado.** Nunca fue cifrado: solo ocultaba la pantalla. No lo uses como control. |
| Multi-local | No existe. Un negocio = una URL. |
| Página privada de QRs | No está enlazada desde la portada y lleva `noindex`, pero **cualquiera con la URL puede abrirla**. No hay login. Privacidad real exigiría autenticación/servidor, incompatible con «0 € y 100 % local». |

## 3. Nivel de seguridad según el premio

- **Premio de 1–3 € (café, barra):** el QR 2 de auto-sello es suficiente. El coste de saltárselo es mayor que el premio. La racha y el contador son una herramienta de hábito, no de cobro.
- **Premio de ~20 € o canjeable por dinero:** **este diseño no sirve**. Ni el QR 2 ni cualquier «verificado» local que se hubiera añadido. Necesitas un servidor que firme o valide cada sello con clave secreta, un dispositivo en el mostrador o un sistema de cups físicos. Añadir un QR más aquí no lo arregla: el atacante controla el móvil que valida.

No hay un nivel intermedio mágico: sin un verificador que el cliente no pueda editar, la regla es social.

## 4. Modelo de amenaza concreto

**Actores**

- Cliente honesto: quiere su tarjeta y no la manipula.
- Cliente con prisa: cambia la fecha del móvil para «adelantar» el sello.
- Cliente curioso: abre DevTools, edita IndexedDB o importa un JSON modificado.
- Persona que no compró: escanea el cartel desde casa o copia el QR y lo difunde.
- Negocio: quiere saber quién compró. **No puede con este diseño.**

**Lo que un atacante puede hacer**

1. Escanear el QR 2 tantas veces quiera cambiando la fecha: suma sellos.
2. Editar `perfil` en IndexedDB o importar una copia fabricada: suma sellos, premios y racha.
3. Copiar los QRs 2 y 3 y pegarlos en otro sitio: los QR siguen funcionando porque son datos, no credenciales.
4. Reclamar premios en su propio móvil sin comprar: el QR 3 solo comprueba su contador local.

**Lo que NO puede hacer**

- Afectar al móvil de otro cliente: no hay red ni estado compartido.
- Obtener datos de otros clientes desde la página del negocio: allí no hay datos de clientes.
- Falsear el QR 1 de instalación si se publica en HTTPS: apunta a una URL concreta. Aun así, verifica siempre el dominio.

**Mitigaciones deliberadas (y sus límites)**

- `negocio_id` de 16 hex en los QRs 2 y 3 evita mezclar dos locales *si el usuario no edita nada*.
- Clave de periodo en hora local evita el error de UTC, **no** el cambio manual de fecha.
- El QR 3 exige la tarjeta completa y reinicia el ciclo: evita el doble premio por accidente, **no** el premio fabricado.
- Un único `js/flujo-qr.js` con el cerrojo `procesando` evita el bug de doble escaneo del copy-paste anterior.

## 5. Si necesitas control real

Cambia de producto, no de parche:

1. Un backend con clave secreta que emita un token firmado por compra (JWT o HMAC con fecha y cliente).
2. Un dispositivo en el mostrador que valide ese token y guarde la fuente de verdad.
3. El móvil del cliente muestra un estado firmado, no un JSON editable.
4. Define qué pasa sin internet: en un sistema de control real, sin red **no se sella**.

Eso ya no es 100 % local, no es 0 € y no es «el negocio no interviene». Es el coste del premio de 20 €.

## 6. Precisiones que conviene no olvidar

- «Un sello al día» no es una garantía: es una **convención que respeta quien no manipula su móvil**.
- «No se envía a nadie» no significa «no se puede falsear».
- El backup semanal es obligatorio: si pierdes el móvil, pierdes la tarjeta. No hay cuenta desde la que recuperarla.
- Los QRs son de confianza: si alguien los sustituye por otros, la app hará lo que digan esos QRs.
