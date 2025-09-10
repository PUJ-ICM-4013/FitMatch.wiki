```markdown
# Arquitectura del Proyecto Móvil: FitMatch

En este documento vamos a explicar de manera sencilla y clara cómo está pensada la arquitectura de **FitMatch**. La idea es que cualquiera pueda entender cómo se organiza la aplicación, desde lo que puede hacer un usuario hasta cómo se conecta todo por dentro.

---

## 1. Diagrama de Casos de Uso

Para empezar, tenemos el **diagrama de casos de uso**, que básicamente nos muestra qué puede hacer cada tipo de usuario dentro de FitMatch. Los roles principales son: **Comprador**, **Repartidor**, **Vendedor** y el más general que es **Usuario**, que agrupa las funciones comunes para todos.

![Casos de Uso](multimedia/CasosDeUso.png)

Algunas ideas importantes de este diagrama:
- **Usuario**: es como el rol base. Desde aquí se heredan cosas que todos comparten, como registrarse, iniciar sesión, manejar el perfil, enviar mensajes y recibir notificaciones.
- **Comprador**: puede buscar productos, hacer “match”, ver detalles, comprar, pagar, rastrear su pedido y hasta seguir tiendas.
- **Repartidor**: maneja su disponibilidad, puede aceptar o rechazar entregas, ver sus ganancias y entregar los pedidos.
- **Vendedor**: es quien crea productos, administra el inventario, responde reseñas y se encarga de los pedidos.

En resumen, este diagrama nos deja ver el **alcance completo de la app** y cómo se relacionan los diferentes tipos de usuarios con el sistema.

---

## 2. Arquitectura de la Aplicación

FitMatch sigue el patrón **MVVM (Model-View-ViewModel)** junto con **Repository Pattern**. Esto suena técnico, pero la idea es simple: dividir la aplicación en capas claras para que todo esté ordenado, fácil de mantener y escalar.

### Las capas principales

![Capas de arquitectura](multimedia/Screenshot%20from%202025-09-10%2015-16-42.png)

- **UI Layer**: es la capa de la interfaz, donde están los `Composables`, la navegación, el diseño y los `ViewModel` que manejan el estado.
- **Domain Layer**: aquí vive la lógica de negocio. Tiene los casos de uso (acciones concretas que el sistema puede hacer), modelos de dominio y contratos de repositorios.
- **Data Layer**: esta capa sabe cómo traer y guardar datos, ya sea desde el celular (local) o desde internet (remoto). También hace las transformaciones necesarias (mappers).
- **Extern Services**: son servicios externos como la base de datos o APIs.

### Cómo se comunican las capas

![Flujo entre capas](multimedia/Screenshot%20from%202025-09-08%2014-18-28.png)

El flujo es así:
1. El usuario toca algo en la **UI** → el `ViewModel` se entera.
2. El **ViewModel** pide ayuda a un **caso de uso** en el **Domain Layer**.
3. El caso de uso le pide datos al **Repository**.
4. El **Data Layer** busca esos datos (en local o remoto) y los transforma.
5. Todo sube de vuelta hasta la UI, que se actualiza.

Con este esquema logramos que cada parte tenga una responsabilidad clara y que el código sea **más limpio y fácil de probar**.

---

## 3. Diagrama de Clases: Vista de Perfil de Tienda

Ahora, vamos al detalle de la pantalla del **perfil de la tienda**. Aquí tenemos un diagrama de clases que nos muestra qué piezas participan y cómo se conectan.

![Diagrama de Clases](multimedia/DiagramaClasesFitMatch.drawio.svg)

### Colores de las entidades
- **Verde → UI Layer**: lo que tiene que ver con la interfaz.
- **Morado → Domain Layer**: lógica de negocio (casos de uso, modelos).
- **Naranja → Data Layer**: repositorios y mapeadores.

### Cómo fluye la información
1. El usuario entra a la **pantalla de perfil de tienda** (UI Layer).
2. El **ViewModel** invoca el caso de uso `GetStoreProfileUseCase` (Domain Layer).
3. El caso de uso pide datos al **StoreRepository**.
4. El repositorio busca esa info en un **RemoteSource** o **LocalSource** (Data Layer).
5. Los **mappers** convierten la respuesta en un **Domain Model**.
6. El ViewModel actualiza el estado y la UI muestra la información (productos, reseñas, estadísticas, etc.).

Así conseguimos que la pantalla se actualice con datos reales de la tienda, manteniendo la estructura de la arquitectura de manera clara![alt](url)cture.

---

