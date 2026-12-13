# Temas de la comunidad de 2FA

**[Probar temas en línea](https://2fa-themes.pages.dev/)**

Este repositorio público reúne los temas de la comunidad de [2FA](https://github.com/wuzf/2fa). Los autores envían paquetes de temas completos mediante solicitudes de incorporación de cambios (PR). Una vez que el equipo de mantenimiento revisa e integra una propuesta, el tema se puede seleccionar directamente en las versiones de 2FA compatibles con el catálogo de la comunidad.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · **[Español](README.md)** · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Los paquetes se guardan en este repositorio. Los autores pueden incluir un enlace a su propio repositorio como referencia. Si lo eliminan, le cambian el nombre, lo hacen privado o dejan de mantenerlo, los temas ya incorporados siguen aquí y los temas instalados no se ven afectados.

## Usar un tema

En 2FA, abre **Configuración → Apariencia y temas → Temas → Temas de la comunidad**. Elige un tema, revisa la vista previa y aplícalo. Los temas están disponibles desde 2FA 2.0.0. Si usas una versión anterior, actualízala primero. Si el catálogo no está disponible temporalmente, descarga `themes/<manifest.id>/2fa-theme.zip` e impórtalo desde **Apariencia y temas**.

Puedes importar tus temas personales desde un archivo o desde la URL de tu repositorio sin publicarlos en el catálogo.

Para crear un tema, empieza con la plantilla [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Consulta los formatos y las interfaces en las guías del proyecto principal [Temas personalizados](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) y [Temas para toda la interfaz y SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md), ambas en chino.

## Enviar y actualizar temas

La [guía de contribución](../../CONTRIBUTING.md) (en chino) detalla el procedimiento. Conserva únicamente los archivos de la versión actual de cada tema.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Paquete completo del tema listo para instalar
├── theme.json      Identificador de licencia y URL opcional del repositorio del autor
└── LICENSE         Texto íntegro de la licencia original
```

Para actualizar un tema, sustituye el ZIP en el mismo directorio y vuelve a generar `catalog.json`. No añadas directorios con números de versión, archivos ZIP antiguos, submódulos ni punteros de Git LFS. El equipo usa el historial de Git para revisar los cambios. El catálogo de la aplicación solo muestra la versión actual.

El generador obtiene del propio ZIP el nombre, el autor, la descripción, la versión, el identificador del paquete, el tamaño y el hash SHA-256 que se guardan en `catalog.json`. La aplicación descarga los paquetes de este repositorio. No accede al repositorio del autor indicado en los metadatos ni ejecuta sus scripts de compilación en el servidor.

## Comprobaciones del repositorio

Ejecuta estos comandos con Node.js 22 o posterior.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

La integración continua usa `pull_request_target` para ejecutar el flujo de trabajo de la rama de destino. El validador y sus dependencias proceden del commit base exacto de la PR. La rama propuesta se extrae solo como datos. El validador compara cada archivo con el árbol de confianza del commit base. Una PR de tema normal solo puede modificar `themes/**` y `catalog.json`. La comprobación falla si se añaden, modifican o eliminan flujos de trabajo, el validador, pruebas, manifiestos de dependencias, documentación u otros archivos. También se rechazan los enlaces y los directorios `node_modules` de la propuesta. El `.gitignore` de la rama propuesta no determina qué archivos se comprueban.

El validador también comprueba formatos de archivo, listas de recursos, hashes, correspondencia entre el nombre del directorio y el ID del tema, licencias y coherencia del catálogo. El flujo de trabajo solo tiene el permiso `contents: read`. No lee secretos, no ejecuta JavaScript ni scripts de instalación de la rama propuesta, no instala dependencias del repositorio del autor ni integra PR automáticamente. El equipo revisa la funcionalidad, el aspecto, las licencias de los recursos de terceros y el comportamiento del tema en tiempo de ejecución.

El código de las herramientas de este repositorio se distribuye bajo la licencia [MIT](../../LICENSE). Cada tema se rige por la licencia incluida en su directorio y su paquete. Las fuentes, imágenes y demás recursos de terceros conservan sus licencias originales.
