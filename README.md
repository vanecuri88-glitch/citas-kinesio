# KinesioCitas 🩺

Gestor de turnos para kinesiólogos que genera links directos a Google Calendar.  
**Sin login · Sin API · Sin instalación**

## ¿Cómo funciona?

1. Completás el formulario con los datos del paciente
2. Hacés clic en **"Abrir en Google Calendar →"**
3. Google Calendar se abre con el turno ya cargado
4. Confirmás con un clic → queda guardado en tu cuenta

## Funcionalidades

- Tipos de sesión: Evaluación, Tratamiento, Seguimiento, Alta
- Turnos recurrentes (semanal, diario, mensual)
- Calendario mini con puntitos por tipo de sesión
- Historial local de citas (guardado en el navegador)
- Diseño responsive (celular y PC)

## Ver online

👉 **https://TU-USUARIO.github.io/kinesio-turnos**

## Cómo subir a GitHub Pages

1. Crear repositorio en github.com con el nombre `kinesio-turnos`
2. Subir los archivos (o usar los pasos de abajo)
3. Ir a **Settings → Pages → Source: main → Save**
4. En 1-2 minutos el sitio está online

## Subir desde la terminal

```bash
git init
git add .
git commit -m "primera versión"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/kinesio-turnos.git
git push -u origin main
```

## Tecnologías

- HTML + CSS + JavaScript puro
- Sin dependencias ni frameworks
- Funciona offline (historial en localStorage)
