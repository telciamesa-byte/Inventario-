# Inventarios WM — APK con datos actualizables

## 1. Preparar la hoja de Google (una sola vez)
1. En Google Sheets: Archivo > Importar > Subir el Excel del Kardex > "Reemplazar hoja de cálculo" o "Insertar hoja nueva".
2. Archivo > Compartir > Publicar en la web > elegí la hoja del Kardex y el formato **CSV** > Publicar. Copiá el enlace.
3. Abrí `www/config.js` y pegá el enlace en `DATA_URL`.

Aviso: cualquiera que tenga ese enlace puede ver los datos. No lo compartas fuera del equipo.

## 2. Crear el APK (sin instalar nada)
1. Creá un repositorio en GitHub y subí **todo el contenido** de esta carpeta (incluida `.github`).
2. Pestaña **Actions** > "Crear APK" > **Run workflow**. Tarda unos minutos.
3. Entrá a la ejecución terminada y descargá **Inventarios-WM-apk** (zip con `app-debug.apk`).
4. Copiá el APK al teléfono Android e instalalo (permitir instalar de orígenes desconocidos).

## 3. Actualizar los datos (cada vez que haya Kardex nuevo)
1. Importá el Excel nuevo a la hoja publicada, reemplazando la hoja anterior (misma pestaña, mismos encabezados).
2. Esperá unos 5 minutos (Google tarda en refrescar el CSV publicado).
3. En la app, tocá ↻. También se actualiza sola al abrirla. Sin señal, usa la última copia guardada.

Opcional: agregá una columna **Fecha** (ej. 04-12-2026) para que el encabezado muestre la fecha del Kardex.

## Columnas que debe tener la hoja
Cod, Tienda, Formato, UPC, Item Nbr, Nexsys, Signing Desc, Inv Tda, Transito, Brand, UE, Ligue trade, Ligue tienda, Inv Cia, Inventario, PROM VNTAS DIARIO, DOH, Sell Out Wxx (4 semanas), Max.
Si falta alguna, la app lo avisa y sigue con la última copia buena.
