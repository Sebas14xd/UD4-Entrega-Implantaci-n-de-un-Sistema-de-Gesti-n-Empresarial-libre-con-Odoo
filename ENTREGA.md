# Entrega del proyecto: CicloVivo

## 1. Idea de negocio y necesidad que resuelve

CicloVivo es un taller de movilidad eléctrica y economía circular. Repara bicicletas eléctricas, alquila bicicletas reacondicionadas y vende accesorios y repuestos recuperados. El problema organizativo es coordinar solicitudes, presupuestos, disponibilidad de piezas y cobros sin perder el historial del cliente. Odoo permite enlazar esos pasos y conservar una ficha común por cliente, pedido y producto.

Público objetivo: personas que se desplazan diariamente en bicicleta, pequeñas empresas de reparto y visitantes que necesitan alquiler urbano. La diferenciación es el mantenimiento preventivo y la reutilización documentada de componentes.

## 2. Arquitectura Docker

El archivo `docker-compose.yml` define dos servicios:

1. `db`: PostgreSQL 18. El archivo de clave se monta como secreto; el directorio `volumesOdoo/dataPostgreSQL` conserva las bases de datos. El chequeo `pg_isready` informa cuándo acepta conexiones. No se publica el puerto de PostgreSQL.
2. `web`: Odoo 19. Espera al estado saludable de PostgreSQL. El puerto 8069 se limita al equipo local. `volumesOdoo/odoo` conserva el filestore y otros datos; `volumesOdoo/addons` permite alojar módulos propios.

Los contenedores comparten una red privada. `restart: unless-stopped` vuelve a iniciar servicios tras un reinicio del motor Docker, salvo que se hayan detenido manualmente. Los bind mounts persisten en el disco del proyecto aunque se eliminen y creen de nuevo los contenedores.

## 3. Preparación y arranque

1. Instalar Docker Desktop y arrancar su motor Linux.
2. Abrir PowerShell en la carpeta del repositorio.
3. Revisar `secrets/postgres_password.txt` y `config/odoo.conf`. Son credenciales didácticas: cambiarlas antes de cualquier publicación. Si se cambia la contraseña PostgreSQL después de haber inicializado la base de datos, actualizarla también dentro del volumen o recrear el entorno de laboratorio; PostgreSQL no cambia automáticamente la contraseña almacenada por modificar el archivo.
4. Validar la sintaxis y los montajes: `docker compose config`.
5. Descargar imágenes y arrancar: `docker compose up -d`.
6. Verificar: `docker compose ps`. PostgreSQL debe estar `healthy` y Odoo `running`.
7. Si algo falla, consultar `docker compose logs --tail 100 db web`.
8. Abrir `http://localhost:8069`. La primera inicialización puede tardar mientras Odoo prepara la base de datos.

Para reiniciar y demostrar persistencia: anotar un dato inocuo creado en Odoo, ejecutar `docker compose restart`, esperar a que ambos servicios estén listos y comprobar que el dato sigue presente. `docker compose down` elimina contenedores y red, pero deja los bind mounts. No borrar `volumesOdoo` ni usar `down -v` para conservar los datos.

## 4. Base de datos y empresa

En el formulario inicial de Odoo crear la base de datos `odoo`. Usar la contraseña maestra indicada en `config/odoo.conf`. Seleccionar español, país España, moneda EUR y una contraseña de administrador distinta de la clave maestra.

Datos de empresa propuestos (ficticios):

- Nombre: CicloVivo Taller Urbano S.L.
- Actividad: reparación y alquiler de bicicletas eléctricas, venta de repuestos reacondicionados.
- Dirección: Calle del Doctor Fourquet 18, 28012 Madrid, España.
- Teléfono: +34 910 000 246.
- Correo: hola@ciclovivo.example
- Horario: lunes a viernes, 09:00–19:00; sábado, 10:00–14:00.
- CIF ficticio para presentación: B00000000. No usar para operaciones fiscales reales.

Configurar estos datos desde el menú de ajustes de la empresa y comprobar que aparecen en los documentos comerciales.

## 5. Usuarios y permisos

Crear cuentas de demostración con contraseñas distintas y asignar solo los permisos necesarios:

| Cuenta | Perfil sugerido | Uso en la demo |
|---|---|---|
| Administracion CicloVivo | Ajustes/administración | Instalar aplicaciones y mantener configuración |
| Marta Taller | Usuario interno de Inventario y Ventas | Consultar repuestos y tramitar pedidos |
| Leo Recepción | Usuario interno de CRM y Ventas | Registrar consultas, clientes y presupuestos |
| Cliente Demo | Portal, si se habilita el portal | Consultar documentos compartidos |

No compartir contraseñas entre usuarios. Los nombres son ficticios; no introducir datos personales reales en las capturas.

## 6. Aplicaciones y configuración funcional

Instalar al menos estas aplicaciones estándar desde Aplicaciones (puede requerirse quitar el filtro de aplicaciones):

1. **Ventas**: presupuestos, pedidos y clientes.
2. **Inventario**: existencias, ubicaciones y entregas de repuestos.
3. **Facturación/Contabilidad**: facturas y registro de pagos. La localización fiscal debe revisarse antes de emitir documentos reales.
4. **CRM**: oportunidades procedentes de consultas y seguimiento comercial.
5. **Sitio web y Comercio electrónico**: funcionalidad adicional visible requerida en modalidad presencial.

La disponibilidad y nombre exacto de algunas aplicaciones puede variar según la edición/configuración. Confirmar que la aplicación se instaló y aparece en el tablero antes de tomar evidencia. Si no se ofrece Contabilidad en la edición de laboratorio, documentar la limitación y demostrar facturación desde la aplicación Ventas/Facturación disponible, sin afirmar que se registró un pago contable.

### Catálogo sugerido

Crear los productos desde Ventas y habilitar seguimiento de inventario para los bienes físicos. Añadir descripción, precio en euros, política fiscal aplicable al ejercicio y cantidad inicial coherente.

| Producto | Tipo | Precio de ejemplo | Control de existencias |
|---|---|---:|---|
| Revisión urbana e-bike | Servicio | 49,00 € | No |
| Pastillas de freno recuperadas | Almacenable | 18,50 € | Sí, inicial 12 |
| Kit de luces USB reacondicionado | Almacenable | 24,00 € | Sí, inicial 8 |
| Alquiler e-bike, día completo | Servicio | 32,00 € | No |
| Batería reacondicionada 400 Wh | Almacenable | 289,00 € | Sí, inicial 2 |

Usar cantidades solo como datos ficticios de demostración. Comprobar la disponibilidad tras validar un ajuste de inventario.

## 7. Flujo completo para demostrar

### Recorrido principal: consulta a cobro

1. En CRM crear una oportunidad: “Bicicleta urbana: revisión y luces”. Contacto: Cliente Demo. Indicar necesidad, presupuesto aproximado y fecha de seguimiento.
2. Convertir o enlazar la oportunidad con un presupuesto de Ventas para revisión urbana y kit de luces.
3. Confirmar el presupuesto como pedido. Mostrar referencia, líneas, cantidades y total.
4. En Inventario abrir la entrega generada para el kit de luces y validarla. Enseñar el movimiento y el stock actualizado.
5. Desde el pedido crear la factura. Revisar cliente, líneas e importe y publicarla según el flujo disponible.
6. Registrar el pago de demostración con diario y método disponibles; mostrar factura pagada. Si la localización o diario no están configurados, detenerse en factura publicada y explicarlo con precisión.
7. Volver a CRM y mostrar el historial de la oportunidad/cliente. La demo enlaza captación, presupuesto, venta, stock y facturación.

No utilizar una factura fiscal real. El cobro se registra como demostración en una base local.

## 8. Apartado presencial: sitio web integrado

Usar Sitio web para publicar un contenido propio de CicloVivo. El nombre del menú puede variar ligeramente según la versión.

### Inicio: tres bloques distintos como mínimo

1. Portada con “CicloVivo: vuelve a moverte”, descripción de reparación y alquiler, y botón “Ver servicios” enlazado a la página de productos/servicios.
2. Bloque de propuesta de valor con tres mensajes: diagnóstico claro, repuestos recuperados y movilidad diaria.
3. Bloque de llamada a la acción “Reserva una revisión” enlazado a contacto o al catálogo.

### Productos y servicios: tres bloques distintos como mínimo

1. Servicio de revisión e-bike con alcance y precio orientativo.
2. Alquiler diario y condiciones básicas de recogida.
3. Accesorios y repuestos reacondicionados, con productos publicados desde Ventas cuando la edición lo permita.

Incluir imágenes propias o con licencia adecuada, textos y botones con enlaces internos. No dejar texto de plantilla ni productos inventados como si fueran existencias reales.

### Contacto: tres bloques distintos como mínimo

1. Teléfono y correo.
2. Dirección ficticia y horario.
3. Formulario de contacto o instrucciones de reserva, con enlace de vuelta al catálogo.

Si está disponible, probar el formulario con datos ficticios y comprobar que crea un lead en CRM. Si el formulario estándar no genera un lead automáticamente, configurar su acción o documentar honestamente el comportamiento observado. Comprobar menú principal, enlaces, lectura en pantalla y que cada página tiene tres bloques distinguibles.

## 9. Copias de seguridad y continuidad

La persistencia protege contra la recreación de contenedores, pero no sustituye una copia de seguridad. Para una copia entregable, usar Odoo (Gestión de bases de datos → Copia de seguridad) y guardar el archivo fuera de los directorios públicos. No subir copias con datos personales o credenciales al repositorio. Para restaurar, hacerlo en una base separada de laboratorio y verificar también el filestore.

## 10. Evidencias y capturas

Guardar imágenes reales en `capturas/` según la lista de `capturas/README.md`. Ocultar credenciales y datos identificables. Priorizar una captura legible por evidencia: servicios saludables, empresa, usuarios, aplicaciones instaladas, catálogo, pedido y entrega, factura/pago, páginas web y persistencia tras reinicio.

## 11. Guion de presentación: 10 minutos + 2 minutos presencial

| Tiempo | Contenido |
|---|---|
| 0:00–1:00 | Idea CicloVivo, problema y público objetivo |
| 1:00–2:00 | Arquitectura Odoo/PostgreSQL en Docker y persistencia |
| 2:00–3:00 | Empresa, perfiles y aplicaciones elegidas |
| 3:00–7:30 | Demo: oportunidad → presupuesto → pedido → entrega → factura → pago |
| 7:30–9:00 | Qué mejora la trazabilidad y cómo se recuperan los datos tras reiniciar |
| 9:00–10:00 | Dificultades y aprendizajes |
| 10:00–12:00 | Apartado presencial: web, navegación, catálogo y contacto/formulario |

Para exposición dual intensiva de 10 minutos, omitir los dos minutos específicos del apartado presencial o adaptar el guion a las indicaciones del docente. Repartir la demo entre integrantes y ensayar con cronómetro.

### Dificultades y aprendizajes que se pueden explicar si ocurrieron

- La dependencia entre Odoo y PostgreSQL se resuelve esperando al chequeo de salud, no solo al inicio del contenedor.
- Los volúmenes separan la vida de los datos de la vida del contenedor.
- Los permisos por aplicación permiten que cada persona vea solo su trabajo.
- Ventas, Inventario y Facturación se conectan mediante documentos y movimientos, de modo que el mismo pedido explica el recorrido completo.
- El sitio web aporta valor cuando catálogo y datos comerciales coinciden con el ERP.

Reemplazar o completar estos puntos con dificultades realmente encontradas durante la práctica; no afirmar que se probó una operación que no se haya realizado.

## 12. Criterios de la rúbrica cubiertos

- Proyecto con identidad y una necesidad organizativa concreta.
- Odoo 19 y PostgreSQL en Docker Compose; red privada, secreto, estado saludable y persistencia configurados.
- Empresa coherente y perfiles diferenciados descritos para crear en la interfaz.
- Ventas, Inventario, Facturación y CRM propuestos como módulos funcionales.
- Flujo empresarial de oportunidad a pago descrito para ejecutar y evidenciar.
- Sitio web con inicio, productos/servicios, contacto, navegación y al menos tres bloques personalizados por página.
- Integración recomendada del formulario con CRM, sujeta a verificar en la instalación.
- Guion de exposición con tiempos y reflexión.

## 13. Estado verificable de esta entrega

### Realizado en esta instalación

- Docker Compose se validó con `docker compose config -q`. PostgreSQL 18 estaba `healthy` y Odoo 19.0 `running` en `http://localhost:8069`. Los servicios usan volúmenes locales persistentes. Se ejecutó `docker compose restart`; PostgreSQL volvió a `healthy`, Odoo volvió a `running` y, al recargar la web autenticada, seguían presentes la sesión y la portada CicloVivo. Esto comprueba persistencia de configuración visible; la evidencia gráfica todavía falta.
- Inicio de sesión en la base `odoo` con `admin` y la contraseña de laboratorio facilitada por el alumno.
- Se creó y seleccionó la compañía ficticia `CicloVivo Taller Urbano S.L.` con dirección madrileña, teléfono, correo y EUR. La base tenía una compañía de demostración en USD con asientos; por ello se creó una segunda compañía EUR.
- Aplicaciones disponibles/instaladas: Ventas, Inventario, Facturación, CRM y Sitio web.
- Usuarios internos creados: Marta Taller (`marta@ciclovivo.example`), con usuario de Inventario y acceso limitado a sus propios documentos de Ventas; Leo Recepción (`leo@ciclovivo.example`), con acceso limitado a sus propios documentos de Ventas. No se enviaron invitaciones ni se definieron contraseñas para ellos.
- Contacto ficticio `Cliente Demo CicloVivo` (`cliente.demo@ciclovivo.example`) y oportunidad CRM `Revisión urbana y puesta a punto`, con ingreso esperado de 73 EUR.
- Productos: servicio `Revisión urbana e-bike` (49 EUR antes de IVA) y artículo `Kit de luces USB reacondicionado` (24 EUR antes de IVA). Se creó almacén `CicloVivo Taller Urbano S.L.` con código `CV1`; el kit se configuró como almacenable con 8 unidades reales.
- Pedido `S00002` confirmado para una revisión y un kit. Total de demostración 88,33 EUR (73 EUR base + 15,33 EUR de IVA). Se validó su entrega `CV1/OUT/00001`; Odoo la dejó en estado Hecho y el pronóstico del kit bajó a 7 unidades.
- Factura `INV/2026/00001` publicada y pagada dentro de la base local de demostración por 88,33 EUR, mediante el diario Banco y método Manual Payment. Es un asiento simulado en el entorno local, no una transferencia bancaria ni un cargo externo.
- Sitio web publicado y personalizado: Inicio muestra la identidad y descripción de CicloVivo, tres tarjetas de valor (diagnóstico transparente, repuestos circulares, componentes recuperados) y un pie con misión y contacto. Servicios y productos muestra tres fichas propias: revisión e-bike (49 EUR), kit de luces USB reacondicionado (24 EUR) y puesta a punto urbana, además de formulario. Contacto muestra formulario, nombre y datos ficticios del taller, dirección, horario, teléfono y correo. Se verificó que el menú principal ofrece Inicio, Contacta con nosotros y Servicios y productos; las páginas son accesibles en `/`, `/contactus` y `/servicios-y-productos`.
- `capturas/` contiene la lista y el procedimiento, pero todavía no se han guardado imágenes de evidencia.

### Pendiente de la entrega final

1. Guardar capturas auténticas del despliegue, empresa, usuarios, módulos, catálogo, flujo, web y reinicio en `capturas/`.
2. Preparar las diapositivas, coordinar integrantes, ensayar la exposición de 10 minutos (más hasta 2 minutos del apartado presencial) y publicar el repositorio de acuerdo con las instrucciones del centro.
3. Antes de compartir GitHub, cambiar o retirar las credenciales de laboratorio y revisar que no se suban secretos ni datos reales.

La configuración funcional, el flujo de pedido a pago, la persistencia tras reiniciar y las tres páginas web personalizadas ya se han realizado. Las capturas y la exposición son los únicos elementos de entrega aún pendientes.
# Manual operativo completo: de carpeta vacía a entrega demostrable

Esta sección es la receta práctica. Sigue los pasos en orden y marca cada casilla cuando la hayas completado en tu instalación. Los textos de algunos botones pueden variar ligeramente por traducción o edición de Odoo; se indica el nombre del menú en español y, cuando ayuda, su equivalente habitual.

## A. Preparar el equipo y abrir el proyecto

1. Instala Docker Desktop para Windows si aún no está instalado. Durante la instalación acepta el backend WSL 2 si el instalador lo recomienda y reinicia Windows si lo solicita.
2. Abre Docker Desktop desde el menú Inicio y espera a que indique que el motor está en ejecución. El icono de Docker debe quedar activo.
3. Abre el Explorador de archivos y entra en la carpeta del proyecto `odoo-docker`.
4. Haz clic en la barra de dirección del Explorador, escribe `powershell` y pulsa Enter. Se abrirá PowerShell situado en la carpeta correcta.
5. Comprueba que están los archivos con `Get-ChildItem`. Debes ver `docker-compose.yml`, `config`, `secrets` y `volumesOdoo`.
6. Comprueba que Docker responde con `docker version`. Deben aparecer tanto datos de cliente como de servidor. Si solo aparece cliente, Docker Desktop no terminó de arrancar.
7. Antes de iniciar, abre `secrets/postgres_password.txt` y `config/odoo.conf`. Son credenciales de laboratorio. No compartas capturas que muestren secretos. No cambies la contraseña PostgreSQL una vez creada la base de datos salvo que también se actualice la contraseña del usuario dentro de PostgreSQL.

## B. Validar, iniciar y comprobar los contenedores

1. En PowerShell ejecuta `docker compose config -q`. Si vuelve al prompt sin error, la sintaxis de Compose es válida.
2. Ejecuta `docker compose pull`. Esto descarga las imágenes oficiales `odoo:19.0` y `postgres:18`; la primera descarga puede tardar.
3. Ejecuta `docker compose up -d`. El parámetro `-d` deja los servicios ejecutándose en segundo plano.
4. Espera aproximadamente medio minuto y ejecuta `docker compose ps`.
5. Comprueba que `db` muestre `healthy` y `web` esté `running`. PostgreSQL se considera listo por el chequeo `pg_isready`; Odoo no se inicia hasta que la base de datos esté saludable.
6. Si el servicio no está listo, ejecuta `docker compose logs --tail 100 db web`. Lee el primer error, corrige la causa y vuelve a comprobar `docker compose ps`.
7. Abre el navegador en `http://localhost:8069`. Si no carga aún, espera un minuto y actualiza la página.
8. Guarda la captura `01-servicios-docker.png` mostrando `docker compose ps` con ambos servicios correctos. No incluyas salidas de secretos.

**Qué está ocurriendo:** Compose crea dos contenedores y una red privada. Odoo encuentra PostgreSQL por el nombre del servicio `db`. El puerto 8069 se publica solo en el equipo local; PostgreSQL no tiene puerto público. Los archivos montados desde `volumesOdoo` viven fuera de los contenedores, por eso los datos sobreviven a su recreación.

## C. Crear la primera base de datos de Odoo

1. En la pantalla inicial pulsa **Crear base de datos**.
2. En **Contraseña maestra**, introduce exactamente el valor de `admin_passwd` que aparece en `config/odoo.conf`.
3. En **Nombre de la base de datos**, escribe `odoo` en minúsculas. Es importante que coincida con `dbfilter = ^odoo$`.
4. En **Correo electrónico**, introduce el correo de administración de demostración que usarás, por ejemplo `admin@ciclovivo.example`.
5. Crea una contraseña de acceso del administrador. Debe ser distinta de la contraseña maestra y de la contraseña de PostgreSQL.
6. Selecciona **Español** como idioma y **España** como país si aparece la selección de país.
7. Marca datos de demostración solo si quieres registros de ejemplo para explorar. Para una entrega limpia, déjalo desmarcado y crea el catálogo indicado más adelante.
8. Pulsa **Crear base de datos** y espera sin cerrar el navegador. La inicialización puede tardar varios minutos.
9. Al llegar al tablero, captura la pantalla inicial del sistema sin mostrar credenciales.

**Comprobación:** la página de aplicaciones de Odoo debe cargar y no mostrar error de conexión. Si aparece que la base no está permitida, comprueba el nombre `odoo` y el filtro de `config/odoo.conf`; luego revisa `docker compose logs --tail 100 web`.

## D. Configurar la empresa

1. En el tablero, pulsa el menú de usuario o **Ajustes**. En versiones donde aparezca, usa **Ajustes → Usuarios y compañías → Compañías**.
2. Abre la compañía inicial o pulsa **Nuevo** si no hay ninguna.
3. Rellena el nombre `CicloVivo Taller Urbano S.L.`.
4. Añade la dirección ficticia `Calle del Doctor Fourquet 18`, código postal `28012`, ciudad `Madrid`, país `España`.
5. Añade el teléfono `+34 910 000 246`, correo `hola@ciclovivo.example` y sitio web `www.ciclovivo.example`.
6. Si se pide CIF/NIF, usa el dato ficticio de la guía solo para la demostración local. No emitas documentos tributarios reales con datos inventados.
7. Guarda. Vuelve a abrir la ficha y comprueba que la dirección y el contacto permanecen.
8. Si aparece el selector de compañía en la parte superior, confirma que está seleccionada CicloVivo.
9. Guarda `02-empresa.png` con la ficha visible y sin datos privados.

## E. Crear usuarios con diferentes responsabilidades

En Odoo, los usuarios internos se crean desde Ajustes y se les asignan grupos por aplicación. El cliente de portal tiene un tipo de acceso diferente.

### Crear usuario interno del taller

1. Entra en **Ajustes → Usuarios y compañías → Usuarios**.
2. Pulsa **Nuevo**.
3. Escribe nombre `Marta Taller` y un correo ficticio como `marta@ciclovivo.example`.
4. En derechos de acceso, asigna **Inventario: Usuario** y **Ventas: Usuario**. Evita asignar ajustes de administración a este perfil.
5. Guarda. Si aparece **Enviar invitación**, en una instalación local sin correo saliente puedes omitirla y establecer la contraseña desde el flujo de usuario si está disponible.

### Crear usuario interno de recepción

1. Repite **Nuevo** con nombre `Leo Recepción` y correo `leo@ciclovivo.example`.
2. Asigna **CRM: Usuario** y **Ventas: Usuario**.
3. Guarda y verifica que no tiene permisos de administración ni de inventario que no necesite.

### Administrador y cliente

1. Conserva el usuario inicial como `Administración CicloVivo` o cambia su nombre visible; reserva el acceso administrativo para quien configura la base.
2. Para mostrar un cliente, créalo como contacto desde **Contactos → Nuevo** con nombre `Cliente Demo` y correo `cliente@ciclovivo.example`.
3. Si deseas demostrar portal, abre el contacto y usa **Acción → Conceder acceso al portal** (el nombre puede variar). Comprueba el usuario portal con una sesión de navegador privada y una invitación/cuenta local preparada. No uses el portal para dar permisos internos.
4. Captura `03-usuarios.png`. Oculta correos si la clase exige privacidad.

## F. Instalar aplicaciones necesarias

1. Vuelve al tablero de aplicaciones.
2. Abre **Aplicaciones**. Si solo aparecen recomendaciones, borra el filtro **Aplicaciones** o busca cada módulo por nombre.
3. Busca **Ventas** y pulsa **Instalar**. Espera a que termine antes de instalar el siguiente.
4. Busca e instala **Inventario**.
5. Busca **CRM** e instálalo.
6. Busca **Facturación** o **Contabilidad** e instálalo si la edición disponible lo permite. Odoo Community puede no incluir todas las funciones contables; en ese caso, registra la limitación y demuestra la creación de factura que sí permita tu instalación.
7. Busca **Sitio web** e instálalo para la funcionalidad presencial.
8. Si quieres mostrar productos en web, instala también **Comercio electrónico**. Esto es complementario; la web informativa puede construirse con Sitio web.
9. Regresa al tablero y comprueba que las aplicaciones aparecen como iconos y se abren.
10. Captura `04-aplicaciones.png`.

**Criterio técnico:** con Ventas como módulo principal y CRM, Inventario y Facturación como complementarios se supera el mínimo de tres módulos. Sitio web da respuesta al apartado presencial.

## G. Configurar unidades y productos de CicloVivo

### Crear productos

Para cada artículo, entra en **Ventas → Productos → Productos** (o **Inventario → Productos → Productos**) y pulsa **Nuevo**.

1. Producto `Revisión urbana e-bike`: marcar **Se puede vender**, tipo **Servicio**, precio de venta `49,00` EUR, descripción `Diagnóstico general, ajuste de frenos y comprobación de batería`.
2. Producto `Pastillas de freno recuperadas`: marcar venta y compra si procede, tipo **Bien almacenable** o **Producto**, precio `18,50` EUR y descripción de repuesto reacondicionado.
3. Producto `Kit de luces USB reacondicionado`: tipo almacenable, precio `24,00` EUR.
4. Producto `Alquiler e-bike, día completo`: tipo servicio, precio `32,00` EUR y descripción con duración y condiciones.
5. Producto `Batería reacondicionada 400 Wh`: tipo almacenable, precio `289,00` EUR.
6. En productos físicos, activa seguimiento por cantidad si aparece la opción **Seguimiento de inventario**. Guarda cada producto.
7. No uses impuestos al azar. Para una demo local se puede usar la configuración por defecto; si se van a presentar impuestos españoles, revisar primero la localización fiscal y las instrucciones del docente.

### Fijar existencias de demostración

1. Abre **Inventario → Operaciones → Ajustes de inventario**. En algunas versiones el menú se llama **Recuento físico**.
2. Crea un recuento y añade los productos: 12 pastillas, 8 kits de luces y 2 baterías.
3. Pulsa **Aplicar**, **Validar** o la acción equivalente para confirmar el recuento.
4. Abre cada ficha de producto y verifica que muestra la cantidad disponible esperada.
5. Captura `05-catalogo.png` con los productos y cantidades.

## H. Recorrer CRM → presupuesto → pedido → entrega → factura

### Crear cliente y oportunidad

1. Entra en **Contactos → Nuevo**, escribe `Cliente Demo` y guarda.
2. Abre **CRM → Pipeline** y pulsa **Nuevo**.
3. Título: `Bicicleta urbana: revisión y luces`.
4. Cliente: `Cliente Demo`. Asignado a: `Leo Recepción`. Ingreso esperado: `73` EUR aproximadamente. En notas escribe `Solicita revisión general y un kit de luces; contacto para recogida esta semana`.
5. Guarda la oportunidad y déjala en la primera etapa del pipeline.
6. Captura `06-oportunidad-presupuesto.png` con el nombre de la oportunidad y cliente.

### Crear y confirmar el presupuesto

1. Desde la oportunidad pulsa **Nuevo presupuesto** o entra en **Ventas → Pedidos → Presupuestos → Nuevo**.
2. Cliente: `Cliente Demo`.
3. Añade dos líneas: una `Revisión urbana e-bike` con cantidad 1 y un `Kit de luces USB reacondicionado` con cantidad 1.
4. Revisa precios y total (73,00 EUR antes de impuestos con los precios propuestos).
5. Pulsa **Guardar**. Comprueba que el cliente, productos y total son correctos.
6. Pulsa **Confirmar** para convertirlo en pedido de venta.
7. Captura la referencia del pedido y sus líneas. La confirmación de producto almacenable suele crear una entrega.

### Validar salida de inventario

1. Desde el pedido abre el botón inteligente **Entrega**. Si no aparece, ve a **Inventario → Operaciones → Entregas** y busca por referencia de pedido o cliente.
2. Abre la transferencia correspondiente y comprueba que incluye una unidad del kit de luces.
3. Pulsa **Comprobar disponibilidad** si está pendiente; la existencia debe ser suficiente.
4. Pulsa **Validar** y confirma la operación cuando Odoo lo solicite.
5. Regresa al producto kit de luces y verifica que su cantidad disponible bajó de 8 a 7 (puede mostrarse otra cantidad si hubo movimientos previos).
6. Captura `07-pedido-entrega-stock.png` con la transferencia validada y el movimiento de stock.

### Facturar y registrar cobro de demostración

1. Regresa al pedido de venta.
2. Pulsa **Crear factura**. Selecciona **Factura regular** si aparece el selector y confirma.
3. Revisa líneas, cliente, dirección y total. Pulsa **Confirmar/Publicar** según el estado del documento.
4. Si Odoo pide diario o configuración contable, instala/configura la localización correspondiente solo para laboratorio y sigue las indicaciones del centro. No inventes un pago si no aparece el botón.
5. Si existe la acción **Registrar pago**, selecciónala, usa un diario de banco/caja de demostración, fecha actual y el importe total; confirma.
6. Comprueba que la factura queda **Pagada** o **En pago**. Si solo se llegó a factura publicada, captura ese estado y explica que el pago requiere configurar la contabilidad de la edición instalada.
7. Captura `08-factura-pago.png`.

## I. Crear el sitio web de tres páginas personalizadas

### Publicar el sitio

1. Abre la aplicación **Sitio web**.
2. En la configuración inicial selecciona una plantilla sobria y un nombre de sitio `CicloVivo`. La plantilla solo proporciona estructura: reemplaza textos, fotos y botones genéricos.
3. Usa **Editar** para entrar en el editor visual. Arrastra bloques de contenido desde el panel lateral y pulsa **Guardar** después de cada página.
4. Para crear páginas usa el menú **Sitio → Páginas → Nueva página** o la opción **Nueva página** disponible en la barra superior.
5. En las opciones de página, marca **Añadir al menú** para que se muestre en la navegación.

### Página de inicio `/`

Añade al menos estos tres bloques separados:

1. **Portada**: título `CicloVivo: vuelve a moverte`, texto `Reparamos y alquilamos bicicletas eléctricas con repuestos recuperados en Madrid`, El menú permite abrir Servicios y productos; en versiones futuras se puede añadir un botón `Ver servicios` hacia `/servicios-y-productos`.
2. **Tres ventajas**: diagnóstico transparente; componentes recuperados; puesta a punto para uso diario. Usa tres columnas o tarjetas con iconos.
3. **Llamada a la acción**: título `¿Tu bici necesita una revisión?`, El botón superior `Contacta con nosotros` enlaza a `/contactus`.

Elimina los bloques de demostración que no se adapten al negocio. Comprueba los dos enlaces haciendo clic en **Guardar** y luego visitando la página en modo público.

### Página `/servicios`

Añade al menú una página llamada **Servicios y productos**. Coloca como mínimo tres bloques:

1. **Revisión urbana e-bike**: qué incluye, precio orientativo 49 EUR y botón a contacto.
2. **Alquiler diario**: bicicleta revisada, casco sujeto a disponibilidad, 32 EUR/día; botón `Consultar disponibilidad` hacia contacto.
3. **Repuestos recuperados**: describe pastillas, luces y baterías revisadas; enlaza al catálogo de comercio electrónico si está instalado.

Usa fotos propias o con licencia apta para reutilización y texto original. Si activas publicación de productos, comprueba que el precio coincide con Ventas y que no se promete stock inexistente.

### Página `/contacto`

Añade al menú una página llamada **Contacto**. Coloca como mínimo tres bloques:

1. **Datos directos**: `+34 910 000 246` y `hola@ciclovivo.example`.
2. **Visítanos**: dirección ficticia, Madrid y horario de apertura.
3. **Contacto o reserva**: formulario si está disponible y un botón para volver a servicios.

Si insertas el formulario estándar, abre la web pública en una ventana privada, envía un mensaje de prueba con identidad ficticia y revisa qué aplicación recibió el envío. Para verificar integración con CRM, abre CRM y busca una nueva oportunidad/lead. Si no se creó automáticamente, configura en el formulario la acción de crear oportunidad si esa opción existe; si no está disponible, no afirmes que hay integración.

### Probar la navegación y tomar evidencia

1. Abre la web sin estar en modo edición.
2. Desde el menú principal entra a Inicio, Servicios y productos, Contacto.
3. En Inicio pulsa **Ver servicios** y comprueba que abre la página correcta.
4. En Servicios pulsa contacto y vuelve a probar el enlace.
5. Comprueba que ninguna página conserva texto genérico de la plantilla, que las imágenes cargan y que los bloques se distinguen claramente.
6. Captura `09-web-inicio.png` y `10-web-servicios-contacto.png`.

## J. Probar persistencia de los datos

1. En Odoo crea o conserva el producto de prueba `Prueba persistencia CicloVivo` con precio `1,00` EUR. Anota exactamente el nombre.
2. En PowerShell ejecuta `docker compose restart`.
3. Espera unos 30–60 segundos y ejecuta `docker compose ps` hasta que PostgreSQL esté `healthy` y Odoo `running`.
4. Actualiza el navegador, inicia sesión y busca `Prueba persistencia CicloVivo`.
5. Comprueba que sigue existiendo. Si también configuraste empresa y pedido, confirma que siguen presentes.
6. Captura `11-persistencia.png` con la ficha encontrada y sin credenciales.
7. Elimina el producto de prueba si la base de datos te lo permite y no afecta a la demo.

No uses `docker compose down -v`. `docker compose down` conserva las carpetas montadas. Si se borra `volumesOdoo`, se elimina la persistencia demostrada.

## K. Preparar la carpeta de entrega y GitHub

1. Revisa `README.md`, este documento y la carpeta `capturas`.
2. Copia las capturas auténticas a `capturas/` usando los nombres sugeridos. No añadas pantallas inventadas ni pantallas con credenciales.
3. Comprueba qué archivos entrarían al repositorio con `git status --short`.
4. Verifica que `volumesOdoo/dataPostgreSQL` y `volumesOdoo/odoo` no aparecen en `git status`; están excluidos por `.gitignore`.
5. No subas copias de seguridad de base de datos, contraseñas reales ni información personal.
6. Confirma con el grupo qué credenciales de laboratorio se van a entregar. Sustituye las claves temporales antes de publicar y no subas credenciales que se usen en otros servicios.
7. Sube el repositorio a GitHub según las instrucciones del centro. Adjunta también las diapositivas de la presentación y añade los integrantes en el comentario de Classroom, como pide la tarea.

## L. Lista final de aceptación de la rúbrica

Antes de la exposición, un integrante debe comprobar cada punto:

- [ ] El tema tiene una identidad reconocible y resuelve una necesidad realista de organización.
- [ ] `docker compose ps` muestra Odoo en ejecución y PostgreSQL saludable.
- [ ] La base `odoo` se puede abrir tras reiniciar los contenedores.
- [ ] La empresa tiene nombre, actividad y datos de contacto coherentes.
- [ ] Se ven al menos dos roles distintos además del administrador.
- [ ] Están instalados y se pueden abrir mínimo tres módulos relacionados con el negocio.
- [ ] Se puede narrar y enseñar oportunidad, presupuesto, pedido, stock y factura; el pago se enseña solo si fue realmente registrado.
- [ ] La web tiene portada, servicios/productos y contacto, enlazadas desde un menú funcional.
- [ ] Cada página tiene al menos tres bloques propios y no conserva contenido genérico de plantilla.
- [ ] Las capturas son reales, legibles y no filtran credenciales.
- [ ] La exposición se ha ensayado para respetar los 10 minutos y, si corresponde, hasta 2 minutos adicionales del apartado presencial.
- [ ] Se explican dificultades que ocurrieron realmente y qué aprendió el grupo.



