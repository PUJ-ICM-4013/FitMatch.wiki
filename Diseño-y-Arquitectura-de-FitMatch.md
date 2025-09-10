# FitMatch - Arquitectura del Proyecto

**FitMatch** es una aplicación móvil inspirada en el estilo de Tinder, pero enfocada en la moda.  
En esta sección vamos a explicar **cómo está organizada su arquitectura**, para que sea fácil de entender y mantener.  

---

# 1. Diagrama de Casos de Uso

El **diagrama de casos de uso** nos muestra qué puede hacer cada tipo de usuario dentro de FitMatch:  
Comprador, Repartidor, Vendedor y el rol general de Usuario, que agrupa las funciones comunes.

<img src="https://github.com/PUJ-ICM-4013/FitMatch/blob/main/multimedia/CasosDeUso.png" alt="Casos de Uso" width="700"/>

**Ideas principales:**
- **Usuario**: registro, inicio de sesión, perfil, mensajería y notificaciones.  
- **Comprador**: búsqueda, match, carrito, compras, pagos, reseñas, seguimiento de pedidos.  
- **Repartidor**: disponibilidad, aceptar pedidos, entregar pedidos, ganancias.  
- **Vendedor**: crear productos, gestionar inventario, procesar pedidos, responder reseñas.  

En resumen, este diagrama nos ayuda a ver **todo el alcance funcional de la app**.

---

# 2. Arquitectura de la Aplicación

FitMatch sigue el patrón **MVVM (Model-View-ViewModel)** junto con **Repository Pattern**.  
Esto permite separar responsabilidades y mantener el código limpio y escalable.

<img src="https://github.com/PUJ-ICM-4013/FitMatch/blob/main/multimedia/Screenshot%20from%202025-09-10%2015-16-42.png" alt="Capas de arquitectura" width="700"/>

### Las capas principales
- **UI Layer**: Composables, navegación, diseño y ViewModels que manejan el estado.  
- **Domain Layer**: casos de uso, modelos de dominio y repositorios abstractos.  
- **Data Layer**: repositorios, fuentes locales, fuentes remotas y mapeadores.  
- **Extern Services**: bases de datos y APIs externas.  

---

### Flujo de comunicación entre capas

El recorrido típico de un dato es el siguiente:

<img src="https://github.com/PUJ-ICM-4013/FitMatch/blob/main/multimedia/Screenshot%20from%202025-09-08%2014-18-28.png" alt="Flujo entre capas" width="600"/>

1. El usuario toca la UI → el **ViewModel** se entera.  
2. El **ViewModel** ejecuta un **caso de uso** en el Domain Layer.  
3. El caso de uso pide datos al **Repository**.  
4. El **Repository** busca los datos en el **Data Layer** (local o remoto).  
5. Los **mappers** convierten la respuesta a modelos de dominio.  
6. La información regresa y se muestra en la UI.  

Así logramos una arquitectura clara, modular y fácil de probar.

---

# 3. Diagrama de Clases: Perfil de Tienda

Finalmente, tenemos el **diagrama de clases** relacionado a la pantalla de perfil de tienda.  
Aquí se muestra cómo se conectan las entidades de cada capa.

<img src="https://github.com/PUJ-ICM-4013/FitMatch/blob/main/multimedia/DiagramaClasesFitMatch.drawio.svg" alt="Diagrama de Clases - Perfil de Tienda" width="700"/>

### Colores de las entidades
- 🟩 **Verde**: UI Layer (pantallas, ViewModels).  
- 🟪 **Morado**: Domain Layer (casos de uso, modelos de negocio).  
- 🟧 **Naranja**: Data Layer (repositorios, mapeadores).  

### Flujo dentro del perfil de tienda
1. El usuario abre la pantalla de **perfil de tienda**.  
2. El **ViewModel** ejecuta `GetStoreProfileUseCase`.  
3. El caso de uso habla con el **StoreRepository**.  
4. El repositorio consulta un **RemoteSource** o **LocalSource**.  
5. Los **mappers** transforman la respuesta a un modelo de dominio.  
6. La UI se actualiza mostrando productos, reseñas y estadísticas.  

