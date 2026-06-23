# TembiapoPY

Sistema de gestión de empleo inclusivo local desarrollado como aplicación web standalone. Permite la interacción entre postulantes y empresas para publicar, buscar y postular a vacantes laborales, con funcionalidades de entrevistas y gestión de perfiles.

---

## Características

- Autenticación por roles (Postulante / Empresa)
- Publicación y búsqueda de vacantes laborales por rubro
- Gestión de currículum vitae (perfil profesional)
- Postulación a ofertas con adjunto automático del CV
- Modal de detalle de postulación para el postulante
- Convocatoria a entrevista con fecha, hora y lugar (desde el perfil empresa)
- Notificación de convocatorias pendientes al iniciar sesión
- Eliminación de postulaciones
- Interfaz flotante (toast notifications) sin uso de alerts nativos
- Diseño responsive adaptable a móviles y tablets
- Persistencia de datos en LocalStorage

---

## Tecnologías utilizadas

- HTML5
- CSS3 (Variables, Grid, Flexbox, Media Queries)
- JavaScript (Vanilla, sin frameworks)
- LocalStorage para almacenamiento del lado del cliente

---

## Cómo ejecutar

1. Cloná o descargá este repositorio.
2. Abrí el archivo `tembiapopy.html` en tu navegador web preferido (Chrome, Firefox, Edge, etc.).
3. No requiere instalación de dependencias ni servidor.

---

## Credenciales de prueba

### Postulante
- Usuario: `usuario1`
- Contraseña: `123456`

### Empresa
- Usuario: `empresa1`
- Contraseña: `123456`

---

## Estructura del proyecto

```
tembiapoPY/
└── tembiapopy.html
    ├── Estilos CSS (paleta paraguaya, componentes, toasts, modales, responsive)
    ├── Estructura HTML (login, dashboard postulante, dashboard empresa, modales)
    └── Lógica JavaScript
        ├── Gestión de sesión y roles
        ├── CRUD de vacantes y postulaciones
        ├── Sistema de notificaciones toast
        ├── Convocatorias a entrevista
        └── Persistencia en LocalStorage
```

---

## Paleta de colores

| Color       | Código    | Uso                           |
|-------------|-----------|-------------------------------|
| Rojo        | `#D52B1E` | Botón primario, acentos       |
| Azul        | `#0038A8` | Header, textos principales    |
| Dorado      | `#E5A93B` | Acentos, badges               |
| Fondo       | `#F4F6F9` | Fondo general de la app       |
| Superficie  | `#FFFFFF` |Tarjetas, contenedores        |

---

## Flujo de uso

1. Iniciar sesión con las credenciales de prueba.
2. **Postulante:**
   - Buscar ofertas por puesto o rubro.
   - Ver perfil y editar currículum.
   - Postularse a vacantes.
   - Ver detalle de postulaciones (salario, empresa, datos de entrevista si fue convocado).
   - Eliminar postulaciones.
3. **Empresa:**
   - Publicar nuevas vacantes.
   - Ver listado de empleos publicados y eliminarlos.
   - Revisar postulantes recibidos.
   - Convocar a entrevista enviando fecha, hora y lugar.

---

## Notas

- Los datos se almacenan en el LocalStorage del navegador. Si se limpia la caché, se pierde la información cargada.
- El archivo `icono.png` debe estar en la misma carpeta que `tembiapopy.html` para que se visualice correctamente el icono en el login.
- Proyecto desarrollado con foco en accesibilidad y usabilidad local.

---

## Licencia

Uso educativo y demostrativo.
