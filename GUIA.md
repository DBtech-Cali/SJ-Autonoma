# Tienda San José — Guía de puesta en marcha

Aplicación web (HTML, CSS y JavaScript sin frameworks) para registrar ventas, inventario y ganancias de la tienda autónoma. Funciona con Firebase **Realtime Database** (plan gratuito) y se publica en GitHub Pages.

## 1. Probarla primero (sin Firebase)

Abra `index.html` (o publíquela). Mientras `js/config.js` tenga los datos de ejemplo, la app corre en **modo demostración**: los datos quedan solo en ese navegador. Sirve para ensayar todo el flujo.

- Clave de administrador provisional: **tienda2026** (cámbiela en el paso 5).
- Administrador → Productos → **Cargar los productos iniciales** (carga la tabla entregada y el código `000` de Visita).

## 2. Crear el proyecto en Firebase

1. En <https://console.firebase.google.com> cree un proyecto (se puede desactivar Google Analytics).
2. **Build → Realtime Database → Crear base de datos.** Elija la región y comience en *modo bloqueado*.
3. En la pestaña **Reglas**, pegue el contenido de `reglas-database.json` y publique.
4. **Build → Authentication → Comenzar → Método de acceso → Anónimo → Habilitar.**
   (Si prefiere no usar autenticación, ponga `usarAuthAnonima: false` en `config.js` y en las reglas cambie `"auth != null"` por `true`; es menos protegido.)
5. **Configuración del proyecto → Tus apps → Web (`</>`)** y registre una app. Copie los datos que muestra.

## 3. Conectar la app

Abra `js/config.js` y reemplace los valores de `firebase` (`apiKey`, `authDomain`, `databaseURL`, `projectId`, `appId`). El `databaseURL` está arriba de los datos en Realtime Database; si la región no es EE. UU. tiene la forma `https://NOMBRE-default-rtdb.REGION.firebasedatabase.app`.

> Cuando los datos sean reales, el aviso amarillo de “modo demostración” desaparece.

## 4. Publicar en GitHub Pages

1. Cree un repositorio y suba **todo el contenido de esta carpeta** (con `index.html` en la raíz).
2. Settings → Pages → Branch `main` / carpeta `/ (root)` → Save.
3. Abra la dirección `https://USUARIO.github.io/REPOSITORIO/` en la tablet.

Vercel no es necesario: la app es estática. Si más adelante quiere usarlo, basta con importar el mismo repositorio.

## 5. Cambiar la clave de administrador

Abra `generar-clave.html` (desde la dirección publicada o `localhost`), escriba la clave nueva, copie el código y péguelo en `js/config.js` en `claveAdminHash`. Vuelva a subir el archivo.

## 6. Primer día de uso

1. Administrador → **Productos → Cargar los productos iniciales** (si aún no se hizo).
2. Complete el **costo** de cada producto (sin costo la ganancia aparece inflada). El resumen avisa cuántos faltan.
3. En *Inventario*, para cada producto:
   - **Fija en tienda**: cuántas unidades quiere tener siempre a la vista (ej. 10 Coca-Colas).
   - **Mínimo**: cuando el total (tienda + bodega) llegue a ese número, aparece en “Urgente comprar”.
4. Cree los trabajadores en *Trabajadores* con su código de 3 dígitos. `000` queda para Visita.
5. Producto **Café**: quedó no visible porque la tabla traía precio 0. Edítelo con su precio para mostrarlo.

## Rutina diaria (al cerrar la jornada)

Administrador → Inventario → **Surtir tienda desde bodega**. La app sugiere cuántas unidades pasar para volver a la cantidad fija en tienda (si se vendieron 3, sugiere 3). Ponga esas unidades en la tienda y confirme.

## 7. Rutina semanal (viernes, al cerrar)

1. Administrador → **Conteo de caja**: la app muestra cuánta plata **debe haber en la caja de bodega**. Cuente toda esa caja (después de llevar allí lo vendido; la caja de la tienda con la base para el cambio no se cuenta) y escriba el total. Si falta o sobra plata, la diferencia queda registrada y ajusta la ganancia de ese día. Si se equivocó al escribir lo contado, anule ese conteo y hágalo de nuevo.
2. Administrador → **Respaldo → Copia completa (JSON)** y guárdela en un lugar seguro.

## Cómo funciona (resumen)

- **Venta:** el trabajador elige productos → Pagar → digita su código de 3 dígitos → confirma su nombre → toca los billetes con los que paga, uno por cada billete (ej. 3 toques en $5.000 = $15.000; se muestra lo que falta o el cambio) → Confirmar. Se descuenta el stock y se registra costo, precio y ganancia **vigentes en ese momento** (si el precio cambia mañana, el historial no cambia).
- **Errores:** antes de confirmar, el trabajador quita productos del carrito. Después de confirmar, solo el administrador puede **anular** la venta (Calendario → día → Anular); el stock se devuelve y queda registrada como anulada.
- **Totales confiables:** las ventas de cada día se calculan siempre a partir de la lista de ventas, y cada movimiento de inventario (venta, anulación, compra, surtido, baja) se aplica una sola vez aunque la conexión falle y la operación se reintente.
- **Una sola caja, la caja de bodega.** Allí se lleva cada día lo vendido y de allí se pagan las compras. La caja de la tienda solo guarda la base para el cambio y no se cuenta.
- **Ganancia** = plata en la caja de bodega = ventas − compras pagadas con la caja − gastos pastorales pagados con la caja ± diferencias de los conteos. Las compras pagadas con dinero propio se registran desmarcando “Pagada con la caja de bodega”. El saldo inicial de la caja está en `js/config.js` (`saldoInicialCaja`).
- **Inventario heredado, obsequios y bajas:** no restan de la ganancia porque no sale plata; solo descuentan del inventario.
- **Gastos pastorales:** las utilidades de la tienda se destinan a la pastoral. Cada aporte se registra en Administración → **Pastoral** (fecha, valor, concepto y si salió de la caja). Aparece en el resumen (hoy, mes y acumulado), en el calendario y en el cierre semanal. **Utilidad disponible** = ganancia acumulada − gasto pastoral acumulado. Un gasto registrado por error se anula; no se borra.
- **Costo:** cada compra de reposición actualiza el costo del producto al último valor pagado.
- **Dos inventarios:** *En tienda* es lo que está a la vista y lo que descuentan las ventas (es el número que ven los compradores). *Bodega* es lo guardado. Las compras entran a la bodega (o directo a la tienda si se elige). “Surtir tienda” pasa unidades de la bodega a la tienda. Las mermas se registran en el lugar donde ocurrieron.
- **Cambiar el código de un trabajador:** Trabajadores → Editar → escriba el código nuevo. El anterior deja de funcionar y su historial de consumo se conserva.
- **Sin internet:** la tienda avisa y no deja registrar compras hasta que regrese la conexión (Realtime Database no guarda ventas pendientes de forma duradera en la web).
- **Inactividad:** a los 60 segundos sin tocar la tablet se limpia la compra; el panel de administrador se cierra a los 5 minutos sin uso. Los tiempos se cambian en `config.js`.

## Seguridad (lo que conviene saber)

- La clave está en la aplicación como código (hash); detiene el uso casual, pero una persona con conocimientos técnicos podría saltársela.
- La autenticación anónima evita escrituras automáticas o accidentales desde fuera, pero **no es un control de acceso fuerte**: la configuración de Firebase de una página web es pública. Por eso la copia semanal es la defensa real.
- Dejar la tablet en modo pantalla completa/quiosco (Chrome: menú → *Añadir a la pantalla de inicio*) evita que se navegue a otras páginas.
- Los códigos de 3 dígitos no son secretos: por eso la pantalla muestra el nombre para confirmar. No se guardan cédulas.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación |
| `css/styles.css` | Colores y diseño (variables de color al inicio, con modo claro y oscuro) |
| `js/config.js` | **Único archivo que debe editar**: Firebase, clave, billetes, tiempos |
| `js/db.js` | Conexión a Firebase (y modo demostración) |
| `js/store.js` | Pantalla de la tienda |
| `js/admin.js` | Panel del administrador |
| `js/seed.js` | Productos iniciales |
| `generar-clave.html` | Genera el código de una clave nueva |
| `reglas-database.json` | Reglas e índices para Realtime Database |
