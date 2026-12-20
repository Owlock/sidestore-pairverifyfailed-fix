# SideStore + LiveContainer — PairVerifyFailed recovery

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/owlockgta)
[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/owlockgta)
[![Binance Pay](https://img.shields.io/badge/Binance%20Pay-Support-F3BA2F?style=for-the-badge&logo=binance&logoColor=black)](https://app.binance.com/uni-qr/TBFvSGNT)A tested recovery path for `Handshake failed: RemotePairing(PairVerifyFailed)`. This is an independent case report. Results may vary.

[Leer en español](README.es.md)

## Tested setup

- iPhone 18 Pro Max, iOS 27.0 (24A8428)
- LiveContainer 3.8.16 Release (8db9124), SideStore Nightly 0.7.0-20261206.542+6c257acf
- iLoader 2.4.5 on Windows, free Apple Account, Wi-Fi and LocalDevVPN

## Before you start

Keep LiveContainer installed. Back up important guest app data using available export or backup options. An iPhone backup may not include every guest’s data. Never share pairing files, certificates, passwords, 2FA codes or unredacted logs.

## 1. Renew the pairing

1. Connect the unlocked iPhone to Windows by USB. Accept **Trust** if prompted.
2. Select the phone in iLoader. **Place** can succeed even if the phone later rejects the remote pairing identity.
3. If placing the stored file still fails, use **Delete Stored Pairing** and allow iLoader to create a fresh pairing for the selected phone. Read the confirmation. This discards the stored pairing record, not LiveContainer or its guest apps. If no new record is generated, inspect iLoader’s logs or use the alternative below.
4. Open **Manage Pairing File** (Ctrl+P) and select **Place** beside the combined LiveContainer + SideStore installation.
5. Close LiveContainer from the app switcher. With Wi-Fi and LocalDevVPN active, reopen LiveContainer → SideStore and refresh one app.

Alternatively, use [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases). Select the unlocked device, choose **Remote Pairing → Create**, then **Validate** if available and save the record. Import via **Settings → Pairing File Management → Remote Pairing File**, or follow the [SideStore pairing guide](https://docs.sidestore.io/docs/advanced/pairing-file) for your build. Menu names may vary. Avoid manually editing keys or renaming mixed-format files.

## 2. Only if a separate Anisette sign-in error remains

For example, ADI -45061 can require separate troubleshooting. In this case, remote Anisette was used with On-Device Anisette off and existing custom headers.

In SideStore’s **User Customizations**, select **Reset adi.pb** and read the warning. It signs you out and clears local Anisette provisioning data. The dialog says it preserves the active signing certificate. If you already have working custom headers, select **Keep header customizations** before **Reset & Sign Out**. Otherwise leave it off. Sign back in and complete 2FA privately. Skip this step for a pairing-only error.

This case used Jkcoxson and the custom Client Info from the [earlier login-loop guide](https://github.com/Owlock/sidestore-grandslam-fix). Server behavior can change.

## 3. Refresh and verify

1. In **My Apps**, refresh Shirox and YouTube individually, then LiveContainer. Check the new expiry dates.
2. In LiveContainer’s JIT-Less diagnostics, check app group access and certificate data. Run **Test JIT-Less Mode** and look for success.
3. Open a guest app and check its existing data. A successful JIT-Less test alone does not verify every guest’s data.

In this case all three apps showed 7 days and the JIT-Less test passed. The exact reason the old pairing was rejected remains unconfirmed.

## If it still fails

- Check that the correct phone and combined installation were selected. Create a fresh record before considering a USB trust reset.
- If USB trust itself fails, try another cable or port. As a last resort, use iOS **Settings → General → Transfer or Reset iPhone → Reset → Reset Location & Privacy**. Reconnect and trust again. This resets privacy permissions and computer trust, and does not erase apps.
- Avoid signing out for a pairing-only error. Do not delete LiveContainer. If the error changes, note the exact text and redact logs before sharing.

## References and optional support

- [SideStore troubleshooting](https://docs.sidestore.io/docs/troubleshooting/common-issues)
- [SideStore issue #1813](https://github.com/SideStore/SideStore/issues/1813)
- [LiveContainer JIT-Less setup](https://livecontainer.github.io/docs/faq/jit-less-mode-setup)

This guide is free and unofficial. Optional support is available via [Ko-fi](https://ko-fi.com/owlockgta), [PayPal](https://www.paypal.com/paypalme/owlockgta), or [Binance Pay](https://app.binance.com/uni-qr/TBFvSGNT).

---

# Español

Esta guía documenta un caso concreto. Los resultados pueden variar.

## Emparejamiento

Conecta el iPhone desbloqueado por USB, acepta **Confiar** si se solicita y selecciona el teléfono en iLoader. Si **Place** sigue fallando al renovar en SideStore, usa **Delete Stored Pairing** para descartar el registro guardado y permitir que se cree uno nuevo. Lee el aviso antes de confirmar. No borres LiveContainer.

En **Manage Pairing File** (Ctrl+P), pulsa **Place** junto a la instalación combinada. Cierra LiveContainer desde el selector y ábrelo con Wi-Fi y LocalDevVPN activos. Prueba renovar una app.

Como alternativa, usa [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases), crea un registro en **Remote Pairing**, valídalo si la opción está disponible e impórtalo desde **Pairing File Management → Remote Pairing File**. Los nombres pueden variar.

## Solo si también falla el inicio de sesión

Si aparece un error independiente de Anisette como -45061, revisa la [guía anterior](https://github.com/Owlock/sidestore-grandslam-fix). En este caso se usaba Anisette remoto y encabezados personalizados. **Reset adi.pb** cierra sesión y limpia el aprovisionamiento local. Si ya tenías encabezados personalizados funcionales, marca **Keep header customizations** antes de **Reset & Sign Out**. Vuelve a iniciar sesión y completa el 2FA en privado. Omite este paso si solo falla el emparejamiento.

## Comprobación

Renueva Shirox, YouTube y LiveContainer desde **My Apps**. Comprueba los días restantes y ejecuta **Probar Modo sin-JIT** en el diagnóstico de LiveContainer. Abre una app interna para comprobar sus datos. Una prueba JIT-Less exitosa no confirma por sí sola todos los datos.

Respalda los datos importantes antes de intervenir. No compartas archivos de emparejamiento, certificados ni códigos. Si falla también la confianza USB, prueba otro cable o puerto. Como último recurso, restablece localización y privacidad desde los ajustes de transferencia o restablecimiento del iPhone y vuelve a confiar en el PC. Esto puede solicitar de nuevo permisos de privacidad.

La causa exacta del rechazo anterior sigue sin confirmarse. Un mensaje de colocación correcta solo confirma que se colocó el archivo.
