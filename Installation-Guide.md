* [Installing Chromatik](#installing-chromatik)
* [Installing the Apotheneum Package](#installing-the-apotheneum-package)
* [Configuring the Model](#configuring-the-model)

***

## Installing Chromatik

Apotheneum runs on the Chromatik Digital Lighting Workstation.

* Download the latest [Chromatik pre-release](https://github.com/heronarts/Chromatik/releases/tag/1.1.1-SNAPSHOT-2025-06-27)
  * [MacOS Build](https://github.com/heronarts/Chromatik/releases/download/1.1.1-SNAPSHOT-2025-06-27/Chromatik-1.1.1-SNAPSHOT-MacOS-Apple-Silicon.zip)
  * [Windows Build](https://github.com/heronarts/Chromatik/releases/download/1.1.1-SNAPSHOT-2025-06-11/Chromatik-1.1.1-SNAPSHOT-Win64-Installer.msi)
* Register a [Chromatik account](https://chromatik.co/login)
* Authorize Chromatik with your [ license code](https://chromatik.co/account)<br />
  <img width="344" alt="Screenshot 2025-04-11 at 1 45 12 PM" src="https://github.com/user-attachments/assets/aae91d4b-104c-40aa-82f6-21076ac985fb" />

Running the full two-sided Apotheneum model requires a Chromatik license. Request this on the team WhatsApp thread with the email address you used to register your Chromatik account.

***

## Installing the Apotheneum Package

* Download the latest [Apotheneum release](https://github.com/Apotheneum/Apotheneum/releases/download/2025.05.27/apotheneum-0.0.1-SNAPSHOT.jar)
* Open Chromatik, drag-and-drop the Apotheneum file `apotheneum-0.0.1-SNAPSHOT.jar` onto the application window
* From Chromatik, open the example project file `~/Chromatik/Projects/Apotheneum/Apotheneum.lxp`

Alternately, you many manually install/reinstall `apotheneum-0.0.1-SNAPSHOT.jar` at any time by using the `+` button on the `PACKAGES` section of the `CONTENT` tab on the left pane of the Chromatik UI.

<img width="248" alt="Screenshot 2025-04-11 at 1 49 11 PM" src="https://github.com/user-attachments/assets/e0dac2c7-73f6-46b3-bc2d-161a5555b629" />

<br /><br />When properly installed, you will see Apotheneum listed in your `PACKAGES` list (the warning about version mismatch may be safely ignored).

<img width="209" alt="Screenshot 2025-04-11 at 1 51 50 PM" src="https://github.com/user-attachments/assets/38f3f112-54e0-47d0-89cd-4797b0ae8896" />

### Open the Apotheneum Project

Open the project `~/Chromatik/Projects/Apotheneum/Apotheneum.lxp` using the open folder icon in the top toolbar of Chromatik.

<img width="390" alt="Screenshot 2025-04-11 at 1 56 59 PM" src="https://github.com/user-attachments/assets/8b33d137-a0dc-4085-8640-c67a0dc909fa" />

Save your own copy of this file using the `Save As` icon to the right of the project name.

<img width="381" alt="Screenshot 2025-04-11 at 1 56 10 PM" src="https://github.com/user-attachments/assets/e5a6983c-7ad0-4f68-9380-65026abfb829" />

The application window appears as follows.

![Screenshot 2025-04-11 at 2 01 11 PM](https://github.com/user-attachments/assets/32d00853-03be-4af3-808d-22bc52838517)

***

## Configuring the Model

Toggles are available to configure the behavior of the Apotheneum model in the Chromatik rendering environment. These are available on the `MODEL` tab of Chromatik's left pane in the `INSPECTOR` section beneath `FIXTURES`.

The most crucial controls are indicated below:

- `Interior` &mdash; toggles whether the dual-sided interior LEDs are rendered independent of the exterior faces
- `Mesh UI` &mdash; toggles a net mesh is rendered in the UI, which helps obfuscate the interior surfaces from exterior view

The geometry parameters should not require modification.

<img width="200" alt="Screenshot 2025-04-11 at 2 06 26 PM" src="https://github.com/user-attachments/assets/3e056c43-c9b9-4c0b-ada3-ec89c77224ec" />

