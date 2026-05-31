# MotoRent - Scooters Eléctricos 🛴⚡

> **Libertad Eléctrica, Sin Licencia, Sin Límites**

App mobile de alquiler de scooters 100% eléctricos que no requieren licencia de conducir. Reserva en menos de 60 segundos.

## 🚀 Características Principales

- **📱 Mobile First**: Diseñado específicamente para dispositivos móviles
- **⚡ Scooters 100% Eléctricos**: Cero emisiones, 100% diversión
- **🪪 Sin Licencia**: Solo necesitas tu documento de identidad
- **🗺️ Mapa Interactivo**: Encuentra scooters y estaciones cercanas
- **📱 Bottom Sheet**: Interfaz moderna tipo app nativa
- **🔋 Estado en Tiempo Real**: Batería, autonomía y disponibilidad

## 🛠️ Tecnologías

- **Next.js 15** - Framework React con App Router
- **TypeScript** - Tipado estático
- **Tailwind CSS** - Estilos utilitarios
- **shadcn/ui** - Componentes de UI
- **Lucide Icons** - Iconos modernos

## 📁 Estructura del Proyecto

```
mi-proyecto-ia/
├── src/
│   ├── app/
│   │   ├── page.tsx          # Home - Mapa interactivo
│   │   ├── layout.tsx        # Layout principal
│   │   └── globals.css       # Estilos globales
│   └── components/
│       ├── MobileViewport.tsx    # Contenedor mobile
│       ├── InteractiveMap.tsx    # Mapa interactivo
│       ├── BottomSheet.tsx       # Modal inferior
│       ├── MobileNavigation.tsx  # Navegación mobile
│       └── ui/                   # Componentes shadcn
├── public/
│   ├── moto-detalle.jpg        # Imagen scooter
│   └── portada-estacion.jpg    # Imagen estación
└── blueprint.json              # Documentación del proyecto
```

## 🎯 Componentes Principales

### MobileViewport
Contenedor que simula un dispositivo móvil con marco, notch y botones laterales.

### InteractiveMap
Mapa interactivo que muestra:
- Estaciones de retorno con scooters disponibles
- Marcadores de scooters con indicador de batería
- Ubicación del usuario
- Controles de navegación

### BottomSheet
Modal inferior deslizable con:
- Información detallada del scooter
- Estado de batería y autonomía
- Características y seguro incluido
- Desglose de precios
- Botones de acción (Reservar, Reserva Rápida)

### MobileNavigation
Barra de navegación inferior con pestañas:
- Mapa
- Flota
- Reservas
- Perfil

## 🎨 Diseño

El diseño sigue una estética dark mode con:
- **Color primario**: Electric Blue (#00A3FF)
- **Fondo**: Oscuro (#0D0D0D)
- **Efectos**: Glow y sombras sutiles
- **Bordes redondeados**: Estilo moderno mobile

## 📋 Reglas de Negocio (Actualizadas)

### Sin Licencia Requerida
- ✅ **NO se requiere licencia de conducir**
- ✅ Edad mínima: 16 años
- ✅ Solo documento de identidad

### Precios
- **Scooter Estándar**: $35/día
- **Scooter Premium**: $45/día
- Seguro básico incluido
- Depósito de seguridad: $150 (reembolsable)

### Reservas
- Reserva mínima: 2 horas
- Cancelación gratuita hasta 24hs antes
- Extensión de reserva disponible

## 🚀 Inicio Rápido

```bash
# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev

# Construir para producción
npm run build

# Iniciar en producción
npm start
```

## 📱 Vista Mobile

La aplicación está diseñada para verse dentro de un contenedor que simula un teléfono móvil, mostrando:
- Marco del dispositivo
- Notch superior
- Botones laterales
- Sombra y efectos de profundidad

## 🔗 Enlaces

- [Blueprint Completo](./blueprint.json) - Documentación detallada del proyecto
- [Brief](./Brief.md) - Requisitos del proyecto

---

**MotoRent** - Libertad Eléctrica, Sin Licencia, Sin Límites ⚡