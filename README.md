# Trackup RPA for NALUEC

Robotic process automation that downloads and organizes all the accounting and administrative reports of a company from the Contífico cloud system.

[English](#english) | [Español](#español)

> **Client project.** The source code is private. This repository only describes the work that was done.
>
> **Proyecto de cliente.** El código fuente es privado. Este repositorio solo describe el trabajo realizado.

<p align="center">
  <img src="screenshots/trackup-gui.png" alt="Trackup desktop app" width="90%">
</p>

---

## English

**Trackup** is an RPA robot we built for **NALUEC**, a company that produces and exports traditional frozen Ecuadorian food. Their accounting lives in **Contífico**, and before Trackup someone had to open each module, set the dates, export to Excel and sort the files by hand. Now the robot does it all on its own.

### What it solves

- **Bulk report download**: people, transactions, banks, inventory, remittance guides, chart of accounts, journals, kardex and HR (payroll and bonuses).
- **Kardex per product**: goes through the whole inventory list automatically, even in paginated dialogs with hundreds of pages.
- **Chart of accounts**: expands the full tree (levels 1 to 5) and downloads the journal of every account.
- **Automatic organization**: saves files as `Company > Year > Month > Module`.
- **Resume after interruptions**: if the internet drops, it detects what was already downloaded and continues where it stopped.

### How it is built

- **Python + Selenium** to drive Contífico, using explicit waits instead of fixed sleeps and retries with exponential backoff.
- **"Ghost Clicker"**: detects dynamic or hidden download buttons.
- **Download validation**: waits until `.crdownload` / `.tmp` files disappear before moving each file.
- **Desktop interface** (Tkinter, dark mode) to pick modules by category, dates and destination folder, with a live view and a console tab.
- **Locally encrypted credentials** with Fernet. They never leave the computer.
- **License system** with an activation key bound to the hardware.
- Packaged as a **Windows executable** with PyInstaller.

### Evolution

1. **v1 - v2**: Selenium engine, folder structure and first modules.
2. **v2 - v35**: graphical interface, licensing, special modules (journals, chart of accounts, HR) and resume support.
3. **v3.0**: paginated dialog navigation, kardex per product and the final version delivered to the client.

**Stack:** Python, Selenium, Tkinter, Cryptography (Fernet), PyInstaller

---

## Español

**Trackup** es un robot RPA que hicimos para **NALUEC**, empresa que produce y exporta alimentos tradicionales ecuatorianos congelados. Su contabilidad está en **Contífico**, y antes de Trackup alguien tenía que entrar a cada módulo, poner las fechas, exportar a Excel y ordenar los archivos a mano. Ahora el robot lo hace todo solo.

### Qué resuelve

- **Descarga masiva de reportes**: personas, transacciones, bancos, inventario, guías de remisión, plan de cuentas, libros diarios, kardex y RRHH (roles y décimos).
- **Kardex por producto**: recorre automáticamente toda la lista de inventario, incluso en ventanas paginadas con cientos de páginas.
- **Plan de cuentas**: expande el árbol completo (niveles 1 a 5) y descarga el libro diario de cada cuenta.
- **Orden automático**: guarda los archivos como `Empresa > Año > Mes > Módulo`.
- **Reanudación**: si se corta el internet, detecta lo que ya se descargó y continúa donde quedó.

### Cómo está hecho

- **Python + Selenium** para manejar Contífico, con esperas explícitas en lugar de pausas fijas y reintentos con backoff exponencial.
- **"Ghost Clicker"**: detecta botones de descarga dinámicos u ocultos.
- **Validación de descargas**: espera a que desaparezcan los `.crdownload` / `.tmp` antes de mover cada archivo.
- **Interfaz de escritorio** (Tkinter, modo oscuro) para elegir módulos por categoría, fechas y carpeta de destino, con vista en vivo y pestaña de consola.
- **Credenciales cifradas localmente** con Fernet. Nunca salen del equipo.
- **Sistema de licencias** con llave de activación vinculada al hardware.
- Empaquetado como **ejecutable de Windows** con PyInstaller.

### Evolución

1. **v1 - v2**: motor Selenium, estructura de carpetas y primeros módulos.
2. **v2 - v35**: interfaz gráfica, licencias, módulos especiales (libros diarios, plan de cuentas, RRHH) y reanudación.
3. **v3.0**: navegación en ventanas paginadas, kardex por producto y versión final entregada al cliente.

**Tecnologías:** Python, Selenium, Tkinter, Cryptography (Fernet), PyInstaller
