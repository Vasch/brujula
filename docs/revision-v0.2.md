# Brújula v0.2 — entrega para revisión

Aplicación PWA de planificación personal, HTML/JS sin compilación. Inicia sin datos personales. Almacenamiento local únicamente; sincronización con Drive, Calendar y asistentes pendiente. No se generan alertas ni eventos. Los datos de prueba nunca deben confundirse con datos reales.

## Verificar antes de fusionar
- Revisar seguridad del diff, especialmente que no existan tareas, citas o mediciones reales ni credenciales.
- Abrir en 390×844 y Android: agregar, completar, aplazar, recargar, medir y exportar/importar; probar estados vacíos, falta de almacenamiento, navegación offline y actualización del service worker.
- Manifest: ruta /brujula/, iconos 192/512, maskable. Validar instalación real por HTTPS tras publicación.
- Revisar que cada tarjeta facilite una decisión concreta; priorizar una acción, mantener secundarias plegadas, no inferir disponibilidad sin datos.

Esta rama no conecta datos privados ni publica cambios en main. La comprobación visual e instalación final quedan pendientes de revisión y despliegue.
