# Arquitectura del Sistema

El diseño sigue el modelo 4+1, asegurando modularidad y eficiencia.

## Vistas Principales

### Vista de Caso de Uso

Proyecto Movil

![image](https://github.com/user-attachments/assets/2328a8b9-7109-44ee-9e5b-d7c3cd18aeb0)

Proyecto Web

![image](https://github.com/user-attachments/assets/a3f6dbf8-ace9-4fce-96c7-a15939916c31)


### Vista Lógica
- **Componentes**:
  - Diagrama de Subsistemas (Paquetes).
  - Diagrama de Clases.

Proyecto Movil

```mermaid

   classDiagram
    class MyApp {
        +MyApp()
        +Widget build(BuildContext context)
    }

    class MyHomePage {
        +MyHomePage(String title, GlobalKey navigatorKey)
        +Widget build(BuildContext context)
        +void _login()
        +void _navigateToMenu()
    }

    class AuthService {
        +AuthService(GlobalKey navigatorKey)
        +Future login()
        +Future logout()
    }

    class MenuScreen {
        +MenuScreen(String username)
        +Widget build(BuildContext context)
        +void _logout(BuildContext context)
        +Widget _buildCard(String title, String imagePath, String color, Widget? destination)
    }

    class EquiposScreen {
        +EquiposScreen()
        +Widget build(BuildContext context)
        +Future fetchEquipos()
    }

    class ParticipantsScreen {
        +ParticipantsScreen()
        +Widget build(BuildContext context)
        +Future fetchParticipants()
    }

    class EventosScreen {
        +EventosScreen()
        +Widget build(BuildContext context)
        +Future fetchEvents()
    }

    class EventsListScreen {
        +EventsListScreen()
        +Widget build(BuildContext context)
        +Future fetchEvents()
    }

    class Equipo {
        +String id
        +String nombre
        +String detalle
        +List participants
        +factory Equipo.fromJson(Map json)
    }

    class Participant {
        +String id
        +String nombre
        +String detalle
        +String equipoId
        +factory Participant.fromJson(Map json)
    }

    class Evento {
        +String id
        +String nombre
        +String fechainicio
        +String fechaTermino
        +String facultad
        +factory Evento.fromJson(Map json)
    }

    MyApp --> MyHomePage : Uses
    MyHomePage --> AuthService : Uses
    MyHomePage --> MenuScreen : Navigates to
    AuthService --> EquiposScreen : Navigates to
    AuthService --> ParticipantsScreen : Navigates to
    AuthService --> EventosScreen : Navigates to
    MenuScreen --> EquiposScreen : Navigates to
    MenuScreen --> ParticipantsScreen : Navigates to
    MenuScreen --> EventosScreen : Navigates to
    MenuScreen --> EventsListScreen : Navigates to
    EquiposScreen --> Equipo : Uses
    ParticipantsScreen --> Participant : Uses
    EventosScreen --> Evento : Uses
    EventsListScreen --> Evento : Uses
```

Proyecto Web
```mermaid

classDiagram
    class CountdownTimer {
        +calculateTimeLeft()
        +render()
        -timeLeft: Object
    }
    
    class EventCard {
        +render()
    }
    
    class Footer {
        +render()
    }
    
    class Header {
        +render()
    }
    
    class Home {
        +render()
    }
    
    class Navbar {
        +render()
    }
    
    class Event {
        +nombre: String
        +fechaInicio: String
        +fechaTermino: String
        +facultad: String
    }
    
    class AuthSlice {
        +onChecking()
        +onLogin(payload)
        +onLogout(payload)
    }
    
    class EventSlice {
        +onAddNewEvent(payload)
        +onDeleteEvent()
        +onLoadEvents(payload)
        +onSetActiveEvent(payload)
    }
    
    class Store {
        +configureStore()
    }
    
    class useAuthStore {
        +loginWithGoogle()
        +checkAuthToken()
        +startLogout()
    }
    
    class useEventStore {
        +startLoadingEvents()
    }
    
    class categoriasApi {
        +getCategorias()
    }
    
    class equipoApi {
        +getEquipos()
    }
    
    class eventoApi {
        +getEvents()
    }
    
    class lugaresApi {
        +getLugares()
    }
    
    class participanteApi {
        +getParticipantes()
    }

    Header --> Navbar
    Home --> Header
    Home --> Footer
    Home --> CountdownTimer
    Home --> EventCard
    Home --> Event
    
    EventCard --> Event
    
    AuthSlice --> Store
    EventSlice --> Store
    
    useAuthStore --> AuthSlice
    useEventStore --> EventSlice

    categoriasApi --> Home
    equipoApi --> Home
    eventoApi --> Home
    lugaresApi --> Home
    participanteApi --> Home
```

  - Diagrama de Base de Datos.

```mermaid
classDiagram
    class Usuario {
        -Long id
        -String nombre
        -String email
        -String password
        +registrar()
        +autenticar()
        +actualizarPerfil()
    }

    class Evento {
        -Long id
        -String nombre
        -String descripcion
        -Date fecha
        -String ubicacion
        -Estado estado
        +crear()
        +modificar()
        +cancelar()
        +agregarEquipo()
    }

    class Equipo {
        -Long id
        -String nombre
        -String categoria
        +crearEquipo()
        +agregarMiembro()
        +eliminarMiembro()
        +obtenerMiembros()
    }

    class Participante {
        -Long id
        -String nombre
        -String email
        -String telefono
        +registrar()
        +actualizarDatos()
        +asignarEquipo()
    }

    class Administrador {
        -Long id
        -String rol
        +gestionarEventos()
        +gestionarEquipos()
        +gestionarParticipantes()
    }

    class Inscripcion {
        -Long id
        -Date fechaInscripcion
        -Estado estado
        +registrarInscripcion()
        +confirmarPago()
        +cancelarInscripcion()
    }

    Administrador --|> Usuario
    Participante --|> Usuario
    Evento "1" -- "0.." Equipo
    Equipo "1" -- "1.." Participante
    Evento "1" -- "0.." Inscripcion
    Inscripcion "0..*" -- "1" Participante
```

### Vista de Implementación
- **Detalles Técnicos**:
  - Backend escalable con Amazon S3.
  - Frontend desarrollado con React y Tailwind CSS.

### Vista de Procesos
- Diagramas de actividad para inscripción y evaluación.

### Vista de Despliegue
- Infraestructura basada en servidores cloud con alta disponibilidad.

![image](https://github.com/user-attachments/assets/81af9d80-5ce0-4687-9dec-6fbcfa00ce19)

