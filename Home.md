Welcome to the OrlAI-web wiki!
✅ FLUJO DEFINITIVO COMPLETO – Plataforma de orlas automáticas
________________________________________
🧩 FASE 0: Acceso e inicio de sesión
1.	El usuario accede a tu web pública (por ejemplo: https://orlasinteligentes.com).
2.	Hace clic en “Iniciar sesión” o “Registrarse”.
3.	Puede elegir:
o	Acceder con Google (OAuth).
o	Registrarse con email + contraseña.
4.	Si elige email:
o	Se le envía un correo de verificación.
o	Hasta que no hace clic, no puede continuar.
📌 Tecnología: Supabase Auth – gestiona login, sesión y verificación por email automáticamente.
________________________________________
🎯 FASE 1: Elección del pack
5.	Una vez autenticado, el usuario accede a /select-pack.
6.	Ve los 4 packs con precios e imágenes de ejemplo:
1.	Orla + Foto Individual (con la beca) – 6 €
2.	Orla + Foto Individual (con la beca) + Beca – 9 €
3.	Orla + Foto Individual (con la beca) + Beca + Birrete – 6 €
4.	Orla + Foto Individual (con la beca) + Beca + Birrete – 9 €
7.	Elige uno → se guarda temporalmente en su sesión y se redirige a la siguiente pantalla.
📌 El frontend carga dinámicamente cuántas fotos debe subir según el pack.
________________________________________
🖼️ FASE 2: Subida de imágenes
8.	En /upload, el usuario ve un bloque por cada foto requerida:
o	Ej: si eligió Pack 2 → verá:
	Foto orla
	Foto individual
9.	Cada bloque tiene un título (“Sube tu foto con birrete”) y una zona de subida.
10.	Al hacer clic en un bloque:
o	Se abre el selector de archivos del móvil o PC.
o	Se valida que la imagen sea .jpg o .jpeg. (En el futuro puedes añadir .png, .pdf, etc.)
11.	Cada imagen se sube a Supabase Storage en un bucket privado.
12.	Solo cuando todas las imágenes han sido subidas, aparece el botón “Continuar”.
________________________________________
📝 FASE 3: Relleno de datos
13.	En /form, el usuario rellena un breve formulario:
•	Nombre (como quiere que aparezca en la orla)
•	Género (para construir el prompt)
•	Universidad (selección desplegable)
•	Grado (selección desplegable)
14.	Se valida que estén todos los campos completos.
15.	Se guarda todo en Supabase en una tabla pedidos_temp.
________________________________________
💳 FASE 4: Pago con Stripe
16.	Al hacer clic en “Pagar”, se redirige a Stripe Checkout, con el pack y precio correspondiente.
17.	El usuario completa el pago con tarjeta, Apple Pay o Bizum.
18.	Stripe redirige al usuario a /checkout/success.
📌 Stripe envía un webhook a /api/stripe/webhook indicando que el pago ha sido completado.
________________________________________
🤖 FASE 5: Generación de imágenes vía Flux AI
19.	El backend recibe el webhook de Stripe → consulta en Supabase los datos del usuario y su pack.
20.	Para cada imagen subida y tipo de foto contratada:
•	Se consulta en Supabase la imagen tipo correspondiente a esa universidad + grado.
•	Se construye el prompt IA personalizado (según género, tipo de foto, nombre, etc.).
•	Se hace una llamada POST a la API de Flux AI Kontext Multi-image, adjuntando:
o	Imagen 1 = la que subió el alumno.
o	Imagen 2 = la imagen tipo correspondiente.
21.	Se recibe la imagen generada.
22.	Se sube al bucket fotos-generadas de Supabase Storage.
23.	Se registra en la tabla imagenes_generadas, con:
•	ID usuario
•	Tipo de foto (orla, individual, birrete…)
•	URL imagen generada
•	Fecha de entrega (hoy)
________________________________________
📬 FASE 6: Confirmación al usuario
24.	En /checkout/success, el usuario ve:
“¡Gracias por tu compra! Estamos generando tus imágenes. Las recibirás por correo en un máximo de 48 horas y estarán disponibles en tu área privada.”
25.	El pedido cambia a estado = “en_proceso”.
________________________________________
🕒 FASE 7: Envío del email tras 48 horas
26.	Se programa una Scheduled Function en Vercel:
•	Cada día comprueba qué imágenes tienen fecha_entrega + 48h == hoy.
•	Se envía un correo automático con:
o	Enlace directo a /mis-fotos
o	Enlace de descarga si quieres añadirlo
27.	Se actualiza el estado del pedido a “entregado”.
📌 Servicio de email recomendado: Postmark, SendGrid o Resend.
________________________________________
🧑‍🎓 FASE 8: Orla grupal automática
28.	Cada vez que se genera una imagen tipo “orla”, el backend consulta a qué promocion_id pertenece (según universidad + grado + año).
29.	Actualiza el contador de esa promoción en la tabla promociones:
•	Campos: total_esperado, total_recibido, url_orla, orla_generada.
30.	Cuando total_recibido == total_esperado, se dispara automáticamente:
•	Una función que recopila todas las fotos de tipo “orla” de esa promoción.
•	Se compone la orla grupal (función backend con Sharp.js, en Vercel).
•	Se genera una imagen final PNG, guardada en Storage.
•	Se guarda en promociones.url_orla.
31.	Se envía un email a todos los alumnos de esa promoción:
“¡Ya está lista tu orla grupal! Puedes verla y descargarla desde tu cuenta.”
________________________________________
🗂️ FASE 9: Visualización de las fotos
32.	El usuario entra a /mis-fotos:
•	Ve sus imágenes generadas, clasificadas por tipo.
•	Si su orla grupal ya está lista → aparece con miniatura y botón “Descargar orla”.
•	Aparece un mensaje:
“Tus imágenes estarán disponibles durante 30 días desde la entrega.”
________________________________________
🧼 FASE 10: Eliminación automática a los 30 días
33.	Otra Scheduled Function (cron job) revisa a diario:
•	Imágenes cuya fecha_entrega + 30 días < hoy.
•	Elimina la imagen de Supabase Storage.
•	Cambia estado a expirada o la oculta del perfil.
________________________________________
📊 Bonus: Panel de administración (futuro)
Puedes construir un panel interno donde tú:
•	Veas pedidos, promociones y estadísticas.
•	Forces generación de una orla manualmente si alguien se retrasa.
•	Descargues orlas por lote para impresión física.
•	Edits plantillas de prompts o imagen tipo por universidad/grado.
________________________________________
🚀 ¿Qué sigue?
Puedo ahora entregarte:
1.	🧱 La estructura inicial del repositorio de Next.js lista para subir a Vercel.
2.	✍️ El backend de generación y webhook Stripe.
3.	📄 Las plantillas de tabla Supabase.
4.	📬 El ejemplo de email post-48h.

