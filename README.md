![Modern Moto para Vector. Centro de control y editor en un Motorola Edge 60 Fusion](docs/img/portada.jpg)

<p align="center">
  <strong><a href="https://github.com/juanitogit/Modern-Moto/releases/download/v0.9.1/Modern-Moto-0.9.1.apk">Descargar APK · v0.9.1</a></strong>
  &nbsp; · &nbsp; <a href="#instalación">Instalación</a>
  &nbsp; · &nbsp; <a href="#compatibilidad">Compatibilidad</a>
  &nbsp; · &nbsp; <a href="https://github.com/juanitogit/Modern-Moto/releases">Versiones</a>
</p>

**Modern Moto** es un módulo de Vector que reorganiza el centro de control moderno de Motorola. Ajusta el brillo y el volumen con dos barras verticales, cambia el perfil de sonido y controla la reproducción desde la misma pantalla. Puedes seguir ordenando tus accesos con el editor de Motorola.

## Novedad de la v0.9.1

Con el centro de control abierto, las teclas de volumen ajustan la barra multimedia que ya tienes a la vista. Al cerrar el panel vuelve a aparecer el control flotante de Motorola.

[![Comparación en el Edge 60 Fusion. Antes aparecía una segunda ventana sobre el reproductor. Ahora se actualiza la barra del panel.](docs/img/version.jpg)](https://github.com/juanitogit/Modern-Moto/releases/tag/v0.9.1)

## Así se ve

| Centro de control | Editar accesos | Estado del módulo | Acerca del módulo |
| :---: | :---: | :---: | :---: |
| [![Panel con dos barras verticales, tarjetas y accesos circulares](docs/img/panel.png)](docs/img/panel.png) | [![Editor del sistema con iconos y etiquetas debajo](docs/img/editor.png)](docs/img/editor.png) | [![Inicio con el estado Módulo activo y el botón Reiniciar SystemUI](docs/img/inicio.png)](docs/img/inicio.png) | [![Versión, autor y dispositivos probados](docs/img/acerca.png)](docs/img/acerca.png) |

Capturas de la interfaz de la v0.9.0 en un Edge 60 Fusion. La v0.9.1 conserva este diseño. Toca una imagen para ampliarla. Se ocultaron el nombre de la red y el operador.

## Funciones

- **Brillo y volumen.** El sol cambia de tamaño con el brillo y muestra una «A» en modo automático. El icono de volumen refleja la salida de audio que detecta Android.
- **Sonido, vibración y silencio.** El selector controla el timbre. «No molestar» se gestiona por separado.
- **Conexiones y música.** Wi‑Fi, zona Wi‑Fi y datos móviles quedan junto al reproductor. Los controles disponibles dependen de la app de música.
- **Panel y notificaciones.** Al deslizar, la animación sigue el dedo. Las dos cortinas comparten el desenfoque de fondo con el teléfono desbloqueado.
- **Accesos rápidos.** El editor muestra los iconos circulares con el nombre debajo. Mantén pulsado un acceso y arrástralo para cambiarlo de sitio.
- **Diagnóstico en vivo.** Modern Moto consulta a SystemUI, indica si faltan accesos y permite reiniciar la interfaz con confirmación.

## Compatibilidad

| Dispositivo | Estado |
| --- | --- |
| **Motorola Edge 60 Fusion** · Android 17 · `A171SVCH.41-15-2` | **Probado** con Vector 2.2 |
| Otros Motorola Edge con el centro de control moderno | Experimental |
| Otros modelos Motorola y versiones de firmware | Experimental si incluyen el panel moderno |

El APK requiere **Android 14 o posterior** y un entorno con **Vector activo**. Puedes probarlo en otros modelos. La compatibilidad depende de los componentes de SystemUI que incluya cada firmware. Una actualización de Android puede cambiarlos.

## Instalación

Si ya usas la v0.9.0, instala el APK sobre la versión anterior, reinicia SystemUI desde Modern Moto y pulsa **Comprobar**.

1. [Descarga el APK firmado](https://github.com/juanitogit/Modern-Moto/releases/latest) e instálalo. En los ajustes de Motorola, busca **Centro de control** y elige el estilo **Moderno**.
2. Abre **Vector → Módulos → Modern Moto** y activa el interruptor.
3. Marca únicamente **IU del sistema** (`com.android.systemui`) y pulsa **Aplicar** si aparece. Vector incluye la propia app automáticamente. Deja **System Framework** sin marcar.
4. Abre **Modern Moto → Reiniciar SystemUI** y confirma. La barra de estado desaparecerá unos segundos y es posible que tengas que desbloquear la pantalla.
5. Desliza desde la esquina superior derecha para abrir el panel. Vuelve a Modern Moto y pulsa **Comprobar**. Debería aparecer **Módulo activo**.

> [!NOTE]
> En la primera activación, si SystemUI aún no responde, la app puede pedir permiso de superusuario para reiniciar la interfaz. Puedes cancelar y hacerlo desde tu gestor de root. Cuando el módulo ya responde, el botón funciona desde SystemUI.

## Si algo falla

| Mensaje o síntoma | Qué hacer |
| --- | --- |
| Pendiente de activación | Comprueba que Vector esté activo y que hayas seleccionado IU del sistema. Reinicia SystemUI. |
| Panel pendiente | Comprueba el estilo moderno, abre el panel una vez y pulsa **Comprobar**. |
| Faltan accesos | En el lápiz de edición, añade los accesos que indique la app. Revisa Wi‑Fi, Zona Wi‑Fi y Datos móviles. |
| Actualización pendiente | Reinicia SystemUI para cargar la nueva versión. |
| Activación parcial o SystemUI no compatible | Desactiva el módulo si la interfaz falla y [envía un informe](https://github.com/juanitogit/Modern-Moto/issues/new?template=compatibilidad.yml). |

**Para volver al panel original**, desactiva Modern Moto en Vector y reinicia SystemUI. El módulo respeta tus ajustes de iconos de la barra de estado, tamaño de letra y accesibilidad.

<details>
<summary><strong>Verificar el APK de la v0.9.1</strong></summary>

El archivo de [Releases](https://github.com/juanitogit/Modern-Moto/releases/tag/v0.9.1) y la [copia del repositorio](build/Modern-Moto-0.9.1.apk) son idénticos. El identificador de la aplicación es `io.local.panel27` y el código de versión es `16`. Android muestra `0.9.1-local.2` porque distribuimos la misma compilación que se probó en el teléfono.

En PowerShell, abre la carpeta donde descargaste el APK y ejecuta

```powershell
Get-FileHash -Algorithm SHA256 .\Modern-Moto-0.9.1.apk
```

Compara el resultado con el [SHA-256 publicado](build/Modern-Moto-0.9.1.apk.sha256).

```text
9cf9ea8ca1dd30780a8f109b963c52d08c3688e1fafa4781ed02a34f008c06f3
```

</details>

---

**Mantenimiento** · [Juanex](https://github.com/juanitogit) &nbsp; · &nbsp; [Telegram @Ju4neex](https://t.me/Ju4neex) &nbsp; · &nbsp; [Informar de un problema](https://github.com/juanitogit/Modern-Moto/issues/new?template=compatibilidad.yml)

Proyecto independiente de la comunidad, sin afiliación con Motorola.
