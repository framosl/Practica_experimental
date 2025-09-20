# Unidad 2: Frameworks (React + CSS Framework)

## Objetivo del proyecto
Migrar un formulario a **React**, aplicar estilos con **Bootstrap** y añadir **validaciones dinámicas** para los campos: Nombre, Correo y Contraseña.

---

## Descripción del proyecto
Este proyecto consiste en un **formulario de registro** desarrollado con React, que incluye:

- Inputs para Nombre, Correo y Contraseña.
- Validaciones en tiempo real:  
  - Correo con formato correcto.  
  - Contraseña con al menos 8 caracteres.  
- Feedback visual en los inputs (verde para válido, rojo para inválido).  
- Botón "Enviar" deshabilitado hasta que todos los campos sean válidos.  
- Estilos modernos con Bootstrap y CSS personalizado.  
- Diseño **responsivo** que se adapta a dispositivos móviles.

---

## Cómo se realizó el proyecto

### Sesión 1 (1h) – Introducción a React

1. Crear el proyecto usando **Create React App**:

```bash
npx create-react-app formulario-react
````

2. Abrir el proyecto en el editor (por ejemplo, **PyCharm o VSCode**).
3. Estructurar los **componentes básicos**:

* `App.js` → Contendrá el formulario principal.
* `index.js` → Entrada principal de React.

4. Crear el **formulario** con los siguientes inputs:

   * Nombre
   * Correo
   * Contraseña

---

### Sesión 2 (1h) – Estilos con framework CSS

1. Instalar **Bootstrap**:

```bash
npm install bootstrap
```

2. Importar Bootstrap en `index.js`:

```javascript
import 'bootstrap/dist/css/bootstrap.min.css';
```

3. Aplicar clases de Bootstrap al formulario:

* `form-control` → Inputs
* `btn` → Botón enviar
* `container` → Contenedor principal

4. Añadir **CSS adicional** en `index.css` para:

   * Centrar el formulario vertical y horizontalmente.
   * Aplicar sombras, bordes redondeados y degradados de fondo.
   * Hacer que el formulario sea **responsivo** para móviles.

---

### Sesión 3 (1h) – Validaciones dinámicas en React

1. Usar **useState** para controlar los valores de los inputs:

```javascript
const [formData, setFormData] = useState({ nombre: '', correo: '', contraseña: '' });
```

2. Validaciones en tiempo real:

* Correo: formato correcto (`regex`).
* Contraseña: mínimo 8 caracteres.
* Nombre: no vacío.

3. Mostrar mensajes de error dinámicos debajo de cada campo si el valor no es válido:

```jsx
{errors.nombre && <div className="invalid-feedback">{errors.nombre}</div>}
```

4. Deshabilitar el botón "Enviar" hasta que todos los campos sean válidos:

```jsx
<button type="submit" className="btn btn-primary w-100" disabled={!isValid}>
  Enviar
</button>
```

5. Al enviar, se muestra un mensaje de éxito y se limpian los campos.

---

## Requisitos del sistema

* Node.js >= 16
* npm >= 8

---

## Instalación del proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/tu-usuario/formulario-react.git
```

2. Entrar en la carpeta del proyecto:

```bash
cd formulario-react
```

3. Instalar dependencias:

```bash
npm install
```

---

## Ejecución

Iniciar la aplicación en **modo desarrollo**:

```bash
npm start
```

* La aplicación se abrirá automáticamente en `http://localhost:3000`.
* Todos los cambios se reflejarán en tiempo real.

---

## Construcción para producción

Generar versión optimizada:

```bash
npm run build
```

* Los archivos se guardarán en la carpeta `build/`.

---

## Estructura del proyecto

```
formulario-react/
├── src/
│   ├── App.js        # Formulario con validaciones
│   ├── index.js      # Entrada principal de React
│   └── index.css     # Estilos modernos y responsivos
├── public/
│   ├── index.html
│   └── favicon.ico
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## Autores

* Nombre: Felix Alexander Ramos Liriano
* GitHub: https://github.com/framosl/Practica_experimental.git
* Institución: Universidad Estatal de Milagro (UNEMI)

---

## Referencias

* [React Documentation](https://react.dev/)
* [Bootstrap Documentation](https://getbootstrap.com/)


