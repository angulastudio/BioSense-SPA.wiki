Esta guía te proporcionará instrucciones detalladas para ejecutar el proyecto en dispositivos iOS utilizando Capacitor y Bluetooth Low Energy (BLE).

## Requisitos Previos

Antes de comenzar, asegúrate de cumplir con los siguientes requisitos:

### Software Requerido:
1. **macOS**: Necesitarás una máquina macOS para poder compilar y ejecutar el proyecto en iOS.
2. **Xcode**: Instala la última versión de [Xcode](https://developer.apple.com/xcode/), ya que es necesario para la compilación en iOS.
3. **Node.js y npm**: Instala la última versión de [Node.js](https://nodejs.org/) y npm. Puedes verificar la instalación con los comandos:
   ```bash
   node -v
   npm -v
   ```
4. **Capacitor CLI**: Asegúrate de tener instalado el CLI de Capacitor.
   ```bash
   npm install -g @capacitor/cli
   ```
5. **CocoaPods**: Necesitarás [CocoaPods](https://cocoapods.org/) para gestionar dependencias de iOS.
   ```bash
   sudo gem install cocoapods
   ```

### Acceso a un Dispositivo iOS:
- **IMPORTANTE**: **El simulador de iOS no soporta Bluetooth**, por lo que necesitarás un **iPhone físico** para realizar las pruebas BLE.

## Pasos para Ejecutar en iOS

Sigue estos pasos desde clonar el repositorio hasta ejecutar la aplicación en tu dispositivo iOS.

### 1. Clonar el Repositorio

Clona el repositorio del proyecto a tu máquina local utilizando Git:

```bash
git clone git@github.com:angulastudio/BioSense-SPA.git
```

Cambia al directorio del proyecto:

```bash
cd BioSense-SPA
```

### 2. Verificar y Modificar el archivo `package.json`

Antes de continuar, **verifica que la línea** `"homepage": "https://angulastudio.github.io/BioSense-SPA",` **no esté presente** en el archivo `package.json`. Esta línea solo es necesaria para el despliegue web y puede interferir con la ejecución en iOS.

1. Abre el archivo `package.json`.
2. Si encuentras la línea `"homepage": "https://angulastudio.github.io/BioSense-SPA",`, elimínala.
3. Guarda el archivo.

### 3. Instalar Dependencias

Instala las dependencias de Node.js y Capacitor:

```bash
npm install
```

### 4. Configurar Capacitor

Una vez instaladas las dependencias, inicializa Capacitor:

```bash
npx cap init
```

Durante este paso, proporciona los siguientes datos:

- **Nombre del proyecto**: El nombre que quieres para tu aplicación.
- **ID del paquete**: Un identificador único como `com.angulastudio.biosense`. (si el nombre esta tomado, elige otro)

### 5. Sincronizar Capacitor con iOS

Sincroniza el proyecto de Capacitor con el entorno de iOS:

```bash
npx cap sync ios
```

Esto asegurará que todos los plugins y configuraciones estén actualizados en la plataforma iOS.

### 6. Abrir el Proyecto en Xcode

Después de la sincronización, abre el proyecto en Xcode:

```bash
npx cap open ios
```

Esto abrirá Xcode con la estructura del proyecto generada por Capacitor.

### 7. Configurar Permisos de Bluetooth en iOS

Es necesario configurar permisos adicionales en iOS para que la aplicación pueda utilizar Bluetooth Low Energy (BLE).

#### a) Editar `Info.plist`

En el archivo `Info.plist` de tu proyecto (ubicado en `ios/App/App/Info.plist`), añade las siguientes entradas para permisos de Bluetooth:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Esta aplicación usa Bluetooth para conectar y comunicarse con dispositivos Bluetooth LE.</string>
<key>NSBluetoothPeripheralUsageDescription</key>
<string>Esta aplicación necesita acceso a Bluetooth para interactuar con dispositivos BLE.</string>
```

(opcional) si deseas que la aplicación también opere en segundo plano, añade el siguiente bloque:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>bluetooth-central</string>
</array>
```

### 8. Instalar Dependencias de iOS con CocoaPods

Dentro del directorio `ios/`, instala las dependencias de iOS utilizando CocoaPods:

```bash
cd ios/App
pod install
```

Esto asegurará que todas las dependencias del proyecto estén correctamente instaladas.

### 9. Conectar el Dispositivo iOS Físico

Conecta tu **iPhone físico** a tu máquina utilizando un cable USB. Asegúrate de que el dispositivo esté autorizado para desarrollo en Xcode.

**Nota**: El **emulador no cuenta con capacidad de Bluetooth**, por lo que es **imprescindible utilizar un dispositivo físico** para realizar las pruebas.

### 10. Compilar y Ejecutar en Xcode

En Xcode:

1. Selecciona tu dispositivo físico desde el menú superior (junto al botón de "Play").
2. Asegúrate de que el esquema de compilación está configurado para el dispositivo iOS y no para el simulador.
3. Haz clic en el botón "Run" o usa el atajo `Cmd + R` para compilar y ejecutar la aplicación en tu dispositivo.

### 11. Depuración en Tiempo Real

Puedes observar la consola de depuración en Xcode para monitorear los logs de la aplicación en tu dispositivo. Esto es útil para verificar las conexiones Bluetooth y solucionar cualquier problema que puedas encontrar.


## Solución de Problemas

### Problemas Comunes:

- **Error con CocoaPods**: Si tienes problemas con `pod install`, asegúrate de que CocoaPods esté actualizado:
  ```bash
  sudo gem install cocoapods
  pod repo update
  ```

- **Permisos de Bluetooth**: Asegúrate de haber configurado los permisos correctos en el archivo `Info.plist`.

- **BLE no funciona en el simulador**: BLE no es compatible con el simulador de iOS. Debes usar un dispositivo físico.

- **Certificados de desarrollo**: Si tienes problemas con los certificados de desarrollo en Xcode, asegúrate de haber iniciado sesión con tu cuenta de desarrollador de Apple y haber configurado los certificados y perfiles correctamente.
