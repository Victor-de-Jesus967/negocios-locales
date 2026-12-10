# Pruebas locales

Chromium headless, contenido local cargado mediante set_content con recursos incorporados para pruebas (navegación HTTP/file bloqueada por el entorno), escritorio 1366×900 y móvil 390×844. Los cinco sitios cargaron seis tarjetas, imágenes SVG, filtros, búsqueda, selección, total, copia de resumen y menú móvil correctamente. Sin errores JavaScript durante la prueba. No se probó publicación real ni WhatsApp/Maps (datos no confirmados).

Validación estática adicional: todas las rutas relativas y anclas declaradas en HTML existen, todos los SVG son XML válidos y los scripts JavaScript pasaron node --check. No se probó el script de despliegue con credenciales reales.
