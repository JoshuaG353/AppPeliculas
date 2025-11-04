# peliculasApp - Aplicación de Películas con Ionic

## Descripción General

MovieApp es una aplicación móvil desarrollada con **Ionic** y **Angular** que permite a los usuarios explorar, buscar y gestionar sus películas favoritas. La aplicación se conecta a **The Movie Database (TMDB) API** para obtener información actualizada sobre películas, incluyendo detalles completos, elenco, calificaciones y más.

## Características Principales

  Exploración de Contenido: Tres secciones principales - Películas nuevas, Cartelera y Populares

  Búsqueda Inteligente: Búsqueda en tiempo real con sugerencias

  Sistema de Favoritos: Almacenamiento local para gestionar películas favoritas

  Organización por Géneros: Las películas favoritas se agrupan automáticamente por categorías

  Detalles Completos: Modal con información extensa de cada película

  Diseño Responsive: Interfaz optimizada para dispositivos móviles


# Arquitectura de la Aplicación
## Estructura de Componentes

src/app/
├── components/                # Componentes reutilizables
│   ├── detalle/               # Modal de detalles de película
│   ├── slideshow-backdrop/    # Carrusel de fondos
│   ├── slideshow-poster/      # Carrusel de posters
│   └── slideshow-pares/       # Carrusel en grid de 2 columnas
├── interfaces/                # Definiciones TypeScript
├── pages/                     # Vistas principales
│   ├── tab1/                  # Pantalla de inicio
│   ├── tab2/                  # Pantalla de búsqueda
│   └── tab3/                  # Pantalla de favoritos
├── pipes/                     # Pipes personalizados
│   ├── imagen.pipe.ts         # Transformador de URLs de imágenes
│   └── pares.pipe.ts          # Organizador de arrays en pares
└── services/                  # Servicios de datos
    ├── movies.service.ts      # Conexión con API TMDB
    └── data-local.service.ts  # Almacenamiento local


## Tecnologías y Dependencias Utilizadas

## Framework Principal

    Ionic 8.0.0: Framework UI para aplicaciones móviles híbridas

    Angular 20.0.0: Framework para aplicaciones web

    TypeScript 5.8.0: Lenguaje de programación tipado

    Capacitor 7.4.4: Runtime para aplicaciones nativas


## Dependencias Principales

{
  "@ionic/angular": "^8.0.0",
  "@angular/core": "^20.0.0",
  "@angular/common": "^20.0.0",
  "@angular/forms": "^20.0.0",
  "@angular/router": "^20.0.0",
  "@ionic/storage-angular": "^4.0.0",
  "@angular/platform-browser": "^20.0.0",
  "swiper": "^11.1.5",
  "@capacitor/core": "7.4.4",
  "rxjs": "~7.8.0",
  "zone.js": "~0.15.0"
}

## Dependencias de Desarrollo

{
  "@angular/cli": "^20.0.0",
  "@angular/compiler-cli": "^20.0.0",
  "@ionic/angular-toolkit": "^12.0.0",
  "@capacitor/cli": "7.4.4",
  "typescript": "~5.8.0"
}


# Instrucciones para Instalación y Ejecución Local

1. Instalar Node.js y NVM (Node Version Manager)

## Actualizar sistema (Linux/macOS)
sudo apt update  # Para Linux
sudo apt install curl wget

## Instalar NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

## Recargar el perfil
source ~/.bashrc  

## Verificar instalación
nvm --version

## Instalar la versión compatible de Node.js
nvm install 20.19.4
nvm use 20.19.4

## Verificar instalación
node --version
npm --version

2. Instalar Ionic CLI Globalmente
npm install -g @ionic/cli@6.20.9

## Verificar instalación
ionic --version


# Instalación del Proyecto

1. Clonar el Repositorio
git clone <https://github.com/JoshuaG353/AppPeliculas.git>
cd peliculasApp

2. Instalar Dependencias
## Dependencias listadas en package.json
npm install

Ejecución del Proyecto

1. Iniciar Servidor de Desarrollo
  ionic serve

2. Opciones de Ejecución
## Abrir automáticamente en el navegador
ionic serve -o

