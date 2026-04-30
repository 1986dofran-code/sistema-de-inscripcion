# Sistema de Inscripcion a Talleres Comunitarios

Aplicacion web fullstack que permite registrar, visualizar y eliminar inscripciones de personas interesadas en participar en talleres comunitarios. Los datos se almacenan en una base de datos SQLite local mediante un servidor Node.js con Express.

---

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla)
- Node.js
- Express
- SQLite3
- CORS

---

## Estructura del proyecto

```
sistema-inscripcion-talleres-db/
├── data/
│   └── inscripciones.db
├── public/
│   ├── index.html
│   ├── estilos.css
│   └── script.js
├── package.json
└── server.js
```

---

## Requisitos previos

- Node.js version 18 o superior
- npm version 8 o superior

---

## Instalacion

1. Clona o descarga el repositorio en tu equipo.

2. Abre una terminal en la carpeta raiz del proyecto.

3. Instala las dependencias:

```bash
npm install
```

4. Crea la carpeta `data` si no existe:

```bash
mkdir data
```

5. Inicia el servidor:

```bash
npm start
```

6. Abre el navegador y accede a:

```
http://localhost:3000
```

---

## Funcionalidades

- Registro de inscripciones con los campos: nombre, correo, edad, telefono, taller y observacion.
- Validacion de datos en el frontend y en el backend.
- Visualizacion de todas las inscripciones registradas ordenadas de la mas reciente a la mas antigua.
- Eliminacion de inscripciones con confirmacion previa.
- Mensajes de exito y error visibles en pantalla.
- Diseno responsivo adaptado a dispositivos moviles.

---

## Validaciones aplicadas

| Campo     | Regla                                              |
|-----------|----------------------------------------------------|
| Nombre    | Obligatorio, minimo 3 caracteres                   |
| Correo    | Obligatorio, formato valido (usuario@dominio.com)  |
| Edad      | Obligatoria, mayor o igual a 12                    |
| Telefono  | Obligatorio, exactamente 10 digitos numericos      |
| Taller    | Obligatorio, debe seleccionarse una opcion valida  |
| Observacion | Opcional                                         |

---

## Endpoints de la API

| Metodo | Ruta                      | Descripcion                          |
|--------|---------------------------|--------------------------------------|
| GET    | /api/inscripciones        | Retorna todas las inscripciones      |
| POST   | /api/inscripciones        | Crea una nueva inscripcion           |
| DELETE | /api/inscripciones/:id    | Elimina una inscripcion por su id    |

---

## Variables de entorno

| Variable | Descripcion                        | Valor por defecto |
|----------|------------------------------------|-------------------|
| PORT     | Puerto donde se ejecuta el servidor | 3000             |

Para usar un puerto diferente, crea un archivo `.env` o define la variable antes de iniciar:

```bash
PORT=4000 npm start
```

---

## Dependencias

| Paquete   | Version  | Uso                                              |
|-----------|----------|--------------------------------------------------|
| express   | ^4.18.3  | Servidor HTTP y manejo de rutas                  |
| cors      | ^2.8.5   | Permite la comunicacion entre frontend y backend |
| sqlite3   | ^5.1.7   | Base de datos local en archivo                   |

---

## Autor
Yesica velez

Proyecto desarrollado con fines educativos para la ensenanza de desarrollo web fullstack con Node.js y SQLite.
