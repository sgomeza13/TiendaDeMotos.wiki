##  1. Nomenclatura
Utiliza nombres descriptivos y en minúsculas con guiones bajos (snake_case ) para variables, atributos y camelCase para funciones.
Utiliza PascalCase para los nombres de clases.
Los nombres de campos en modelos deben ser en minúsculas y descriptivos, separados por guiones bajos.

Los name en las rutas URL deben ser descriptivos,  en minúsculas y con guiones bajos.

## 2. Indentación y Espaciado
Utiliza una indentación de 4 espacios en vez de tabulaciones.

Deja una línea en blanco entre funciones y clases para mejorar la legibilidad del código.

## 3. Comentarios 
Utiliza comentarios para explicar el propósito y la lógica compleja en tu código.

## 4. Importaciones
Usa imports absolutos en lugar de relativos para evitar confusiones.
Evita importar múltiples clases o funciones desde un mismo módulo en una sola línea.

## 5. Manejo de Excepciones
Cuando manejes excepciones, proporciona comentarios significativos o incluso considera el uso de excepciones personalizadas si es apropiado para tu aplicación.

Evita imprimir mensajes de depuración directamente en el código final; en su lugar, utiliza el registro de Django (django.log) para mensajes de registro y depuración.

## 6. Vistas y URL
Utiliza nombres descriptivos para las vistas y las rutas URL.
Separa las rutas URL de manera lógica, agrupando rutas relacionadas en archivos de urls.py separados.

## 7. Formularios y Modelos
Utiliza CamelCase para los nombres de clases de formulario y minúsculas con guiones bajos (snake_case) para los métodos y atributos de clase.

## 8. Gestión de Archivos Estáticos y Multimedia
Utiliza una estructura organizada para los archivos estáticos y multimedia en tu proyecto.
