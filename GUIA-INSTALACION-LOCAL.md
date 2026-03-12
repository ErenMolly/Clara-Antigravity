# Como ver la app Clara en tu ordenador - Guia paso a paso

## Que necesitas antes de empezar

Necesitas tener instalado **Node.js** en tu ordenador. Si no lo tienes:

1. Ve a https://nodejs.org
2. Descarga la version **LTS** (el boton verde grande de la izquierda)
3. Abrelo y sigue los pasos del instalador (dale "Siguiente" a todo)
4. Cuando termine, reinicia tu ordenador

## Paso 1: Descargar el proyecto

Si ya tienes el proyecto descargado en tu ordenador, salta al Paso 2.

Si no, tienes dos opciones:

**Opcion A - Desde GitHub (mas facil):**
- Ve a la pagina del repositorio en GitHub
- Haz clic en el boton verde "Code"
- Haz clic en "Download ZIP"
- Descomprime el archivo ZIP en tu escritorio

**Opcion B - Con Git (si lo tienes instalado):**
- Abre la terminal (en Windows: busca "cmd" o "PowerShell")
- Escribe: `git clone <URL_DEL_REPOSITORIO>`

## Paso 2: Abrir la terminal en la carpeta del proyecto

### En Windows:
1. Abre la carpeta del proyecto con el Explorador de archivos
2. Haz clic en la barra de direcciones (donde aparece la ruta)
3. Escribe `cmd` y pulsa Enter
4. Se abrira una ventana negra (la terminal)

### En Mac:
1. Abre la aplicacion "Terminal" (buscala con Spotlight: Cmd + Espacio)
2. Escribe `cd ` (con espacio al final)
3. Arrastra la carpeta del proyecto a la terminal
4. Pulsa Enter

## Paso 3: Instalar las dependencias

En la terminal, escribe este comando y pulsa Enter:

```
npm install
```

Esto descargara todas las "piezas" que necesita la app. Tardara entre 1 y 3 minutos.
Veras muchos textos pasando por la pantalla - es normal, dejalo terminar.

Cuando termine, veras algo como:
```
added XXX packages in Xs
```

## Paso 4: Configurar tu API key de Gemini

1. Abre la carpeta del proyecto
2. Busca el archivo llamado `.env.local`
   - NOTA: En algunos ordenadores los archivos que empiezan con punto estan ocultos
   - En Windows: en el Explorador, ve a "Vista" y marca "Elementos ocultos"
   - En Mac: pulsa Cmd + Shift + . (punto)
3. Abre el archivo `.env.local` con cualquier editor de texto (Bloc de notas, TextEdit, etc.)
4. Donde dice `PEGA_AQUI_TU_API_KEY`, borra eso y pega tu API key de Gemini
5. Guarda el archivo

El archivo debe quedar asi (con tu key real):
```
GEMINI_API_KEY="AIzaSyD...tu-key-aqui..."
APP_URL="http://localhost:3000"
```

## Paso 5: Arrancar la app

En la terminal (la misma del Paso 3), escribe:

```
npm run dev
```

Veras algo como esto:
```
  VITE v6.x.x  ready in XXXms

  -> Local:   http://localhost:3000/
  -> Network: http://192.168.x.x:3000/
```

Eso significa que la app esta funcionando.

## Paso 6: Ver la app en el navegador

1. Abre tu navegador de internet (Chrome o Edge recomendado)
2. En la barra de direcciones, escribe: `localhost:3000`
3. Pulsa Enter

Deberias ver la app de Clara en la pantalla.

## Que veras en la app

La app simula un telefono movil en el centro de tu pantalla. El flujo es:

1. **Pantalla de bienvenida** - Veras la foto de Clara y el texto "Hola, me llamo Clara". Pulsa el boton para empezar.
2. **Video de presentacion** - Clara se presenta. Pulsa "Continuar".
3. **Permiso de microfono** - Te pedira acceso al microfono. Puedes activarlo o saltarlo.
4. **Test de voz** - Si activaste el micro, di "Hola" para verificar.
5. **Tu nombre** - Escribe tu nombre.
6. **Trato** - Elige si prefieres que Clara te hable de "tu" o de "usted".
7. **Tamano de texto** - Elige texto normal o grande.
8. **Volumen** - Elige volumen normal o alto.
9. **Confirmacion** - Revisa tus preferencias.
10. **Menu principal** - Dos botones:
    - "Hablar contigo" -> Menu de Clara (fondo oscuro con iconos de colores)
    - "Ver el menu principal" -> Panel bancario (fondo claro con tarjetas)

### Los 5 modulos bancarios (desde el menu de Clara):
- **Cuentas y Tarjetas** (icono azul) - Ver saldo y movimientos
- **Recibos** (icono verde) - Ver facturas y pagos
- **Seguros** (icono amarillo) - Ver polizas de seguros
- **Inversiones** (icono morado) - Ver inversiones
- **Hablar con Gestor** (icono rojo) - Contactar con Carmen, tu gestora

## Para parar la app

En la terminal donde escribiste `npm run dev`, pulsa las teclas `Ctrl + C` (las dos a la vez). Eso detiene la app.

## Problemas comunes

### "npm: command not found"
Node.js no esta instalado. Vuelve al principio e instala Node.js.

### La pagina aparece en blanco
Abre la consola del navegador (pulsa F12) y mira si hay errores en rojo. Lo mas comun es que falta alguna dependencia. Prueba a ejecutar `npm install` de nuevo.

### No se oye la voz de Clara
- Asegurate de que el volumen de tu ordenador esta activado
- Usa Chrome o Edge (tienen mejor soporte de voz)
- Si tu API key de Gemini no funciona, Clara usara la voz del navegador automaticamente

### El puerto 3000 esta ocupado
Si otro programa usa el puerto 3000, escribe en su lugar:
```
npx vite --port=3001
```
Y abre `localhost:3001` en el navegador.
