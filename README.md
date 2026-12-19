# Trackup RPA · Proyecto para NALUEC

> 🔒 **Proyecto de cliente.** El código es privado. Aquí solo se explica qué se construyó.

**Trackup** es un robot de automatización (RPA) que hicimos para la empresa **NALUEC**. Descarga y organiza solo toda la información contable y administrativa de su sistema en la nube **Contífico**. Antes, alguien tenía que entrar módulo por módulo, poner fechas, exportar a Excel y ordenar los archivos a mano. Ahora el robot lo hace sin intervención.

## Qué resuelve

- **Descarga masiva de reportes**: inventario, guías de remisión, bancos, plan de cuentas, libros diarios, kardex y RRHH (roles y décimos).
- **Kardex por producto**: recorre automáticamente toda la lista de inventario, incluso en modales con cientos de páginas.
- **Plan de cuentas**: expande el árbol completo (niveles 1 a 5) y descarga el libro diario de cada cuenta.
- **Orden automático**: guarda los archivos como `Empresa › Año › Mes › Módulo`.
- **Reanudación ("Resilio")**: si se corta el internet, detecta lo que ya bajó y continúa donde quedó.

## Cómo está hecho

- **Python + Selenium** para navegar Contífico, con esperas explícitas en lugar de pausas fijas y reintentos con backoff exponencial.
- **"Ghost Clicker"**: detecta botones de descarga dinámicos u ocultos.
- **Validación de descargas**: espera a que desaparezcan los `.crdownload`/`.tmp` antes de mover el archivo.
- **Interfaz gráfica** de escritorio (modo oscuro) para elegir módulos, fechas y carpeta de destino, y ver el progreso en vivo.
- **Credenciales cifradas localmente** con Fernet; nunca salen del equipo.
- **Sistema de licencias** con llave de activación vinculada al hardware.
- Empaquetado como **ejecutable de Windows** con PyInstaller.

## Evolución

1. **v1–v2**: motor Selenium, estructura de carpetas y primeros módulos.
2. **v2–v35**: interfaz gráfica, licencias, módulos especiales (libro diario, plan de cuentas, RRHH) y reanudación.
3. **v3.0**: navegación en modales paginados, kardex por producto y versión final entregada al cliente.

**Stack:** Python · Selenium · Tkinter · Cryptography (Fernet) · PyInstaller
