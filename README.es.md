# SideStore + LiveContainer — recuperación de PairVerifyFailed

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/owlockgta)
[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/owlockgta)
[![Binance Pay](https://img.shields.io/badge/Binance%20Pay-Support-F3BA2F?style=for-the-badge&logo=binance&logoColor=black)](https://app.binance.com/uni-qr/TBFvSGNT)Guía basada en un caso real del error `Handshake failed: RemotePairing(PairVerifyFailed)` al renovar apps. Los resultados pueden variar.

[English version](README.md)

## Entorno probado

- iPhone 18 Pro Max, iOS 27.0 (24A8428)
- LiveContainer 3.8.16 Release (`8db9124`) con SideStore Nightly `0.7.0-20261206.542+6c257acf`
- iLoader 2.4.5 en Windows, cuenta Apple gratuita, Wi-Fi y LocalDevVPN

## Antes de empezar

Mantén LiveContainer instalado. Respalda los datos importantes de las apps internas con las opciones de exportación o copia disponibles. Una copia del iPhone puede no incluir todos esos datos. No compartas archivos de emparejamiento, certificados, contraseñas, códigos 2FA ni registros sin revisar. No revoques certificados ni borres apps durante estos pasos.

## 1. Renovar el emparejamiento

1. Conecta el iPhone desbloqueado a Windows por USB. Pulsa **Confiar** si aparece el aviso.
2. Selecciona el dispositivo correcto en iLoader. El mensaje de **Place** confirma la colocación del archivo. El iPhone aún puede rechazar la identidad remota al verificarla.
3. Si colocar el archivo existente sigue fallando, usa **Delete Stored Pairing** para descartar el registro guardado y permitir que se cree uno nuevo para el teléfono seleccionado. Lee el aviso antes de confirmar. Esto elimina el registro guardado de emparejamiento, no LiveContainer ni sus apps internas. Si no se genera un registro nuevo, revisa los registros de iLoader o usa la alternativa indicada abajo.
4. Abre **Manage Pairing File** (`Ctrl+P`) y pulsa **Place** junto al LiveContainer instalado. Comprueba que sea la instalación combinada con SideStore.
5. Cierra LiveContainer desde el selector de apps. Con Wi-Fi y LocalDevVPN activos, abre LiveContainer → SideStore y prueba renovar una app.

Como alternativa, usa [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases) en Windows. Selecciona el dispositivo desbloqueado, usa **Remote Pairing → Create**, después **Validate** si está disponible y guarda el registro nuevo. Impórtalo desde **Settings → Pairing File Management → Remote Pairing File**, o sigue la [guía de SideStore](https://docs.sidestore.io/docs/advanced/pairing-file) para tu versión. Los nombres pueden variar. Evita editar claves o renombrar archivos de formato mixto a ciegas.

## 2. Si queda un error independiente de cuenta o Anisette

Usa este paso si falla el inicio de sesión o el aprovisionamiento, por ejemplo con ADI `-45061`. En este caso se usaba Anisette remoto con On-Device Anisette desactivado y encabezados personalizados previamente.

En **User Customizations** de SideStore, pulsa **Reset adi.pb** y lee el aviso. Cierra la sesión y borra los datos locales de aprovisionamiento Anisette. Según el aviso, conserva el certificado de firma activo. Si ya tienes encabezados personalizados que funcionaban, marca **Keep header customizations** antes de **Reset & Sign Out**. En otro caso déjalo desmarcado. Inicia sesión y completa el 2FA en privado. Este paso es innecesario si solo falla el emparejamiento.

En este caso funcionó Jkcoxson con el Client Info personalizado de la [guía anterior de inicio de sesión](https://github.com/Owlock/sidestore-grandslam-fix). El comportamiento del servidor puede cambiar. Consulta esa guía si aparece el mismo error de acceso.

## 3. Renovar y comprobar

1. En **My Apps**, renueva Shirox y YouTube individualmente y después LiveContainer. Comprueba el nuevo vencimiento, normalmente 7 días con una cuenta gratuita.
2. En los ajustes de LiveContainer, abre el diagnóstico JIT-Less. Comprueba el acceso al grupo de apps, los datos y la contraseña del certificado. Ejecuta **Probar Modo sin-JIT** y verifica el mensaje de éxito.
3. Abre una app interna y comprueba sus datos. La prueba JIT-Less por sí sola no verifica los datos de cada app. Conserva el respaldo.

## Si continúa el error

- `PairVerifyFailed` indica que falló la verificación remota. Colocar el archivo correctamente no demuestra la causa. Comprueba el dispositivo y genera un registro nuevo antes de considerar restablecer la confianza USB.
- Si falla la confianza USB, prueba otro cable o puerto, desbloquea el iPhone y acepta Confiar. Como último recurso, **Ajustes → General → Transferir o restablecer iPhone → Restablecer → Restablecer localización y privacidad** restablece la confianza y otros permisos de privacidad. Reconecta y vuelve a confiar. No borra las apps, pero puede pedir permisos de nuevo.
- Evita cerrar sesión o restablecer Anisette si solo falla el emparejamiento. Evita borrar o reinstalar LiveContainer. Si cambia el error, anota el texto exacto y oculta datos sensibles antes de compartir registros.

## Referencias y apoyo

- [Solución de problemas de SideStore](https://docs.sidestore.io/docs/troubleshooting/common-issues)
- [Issue #1813 de SideStore](https://github.com/SideStore/SideStore/issues/1813)
- [Configuración JIT-Less de LiveContainer](https://livecontainer.github.io/docs/faq/jit-less-mode-setup)

Guía independiente y no oficial. Si te ayudó, puedes apoyar voluntariamente por [Ko-fi](https://ko-fi.com/owlockgta), [PayPal](https://www.paypal.com/paypalme/owlockgta) o [Binance Pay](https://app.binance.com/uni-qr/TBFvSGNT). La guía es gratuita.
