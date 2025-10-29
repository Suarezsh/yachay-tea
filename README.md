# 🧠 YACHAY TEA (Plataforma Educativa para el Trastorno del Espectro Autista)

**Página Principal del Proyecto (Demo):** [https://sfysh.com/yachay-tea/](https://sfysh.com/yachay-tea/)

[![GitHub license](https://img.shields.io/github/license/Suarezsh/yachay-tea?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Suarezsh/yachay-tea?style=flat-square)](https://github.com/Suarezsh/yachay-tea/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Suarezsh/yachay-tea?style=flat-square)](https://github.com/Suarezsh/yachay-tea/network/members)
[![Versión](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](https://github.com/Suarezsh/yachay-tea/releases)

---

Yachay TEA es una **plataforma educativa digital y lúdica** diseñada para apoyar a **educadores, terapeutas y familias** en el desarrollo de habilidades cognitivas, sociales y lingüísticas en niños con **Trastorno del Espectro Autista (TEA)**.

---

## 🌟 Características Principales

Yachay TEA está diseñado con un doble enfoque: **accesibilidad** y **pedagogía especializada**.

| Característica | Descripción | Tecnología Clave |
| :------------- | :----------- | :---------------- |
| **Offline First** | Los módulos funcionan sin conexión a internet, permitiendo el uso en aulas o entornos domésticos sin red. | HTML5, CSS3, JavaScript |
| **Módulos Lúdicos** | Juegos divididos en tres niveles (básico, funcional, abstracto) enfocados en atención, vocabulario y más. | Bootstrap 5, Font Awesome |
| **Asistente IA Especializado** | Chat inteligente (**Yachay TEA AI**) entrenado en estrategias TEA y recursos pedagógicos. | Gemini API, JavaScript Fetch |
| **Diseño Responsivo** | Totalmente adaptable a computadoras, tabletas y móviles. | Bootstrap 5 |

---

## 🛠️ Estructura del Proyecto

```
yachay-tea/
├── ia/
│   └── index.html          # Chat con la IA Yachay TEA AI
├── vocabulario/
│   ├── index.html          # Menú de temas de Vocabulario
│   └── juego.html          # Lógica del juego (3 niveles)
├── atencion/
│   └── ...                 # Módulos similares a vocabulario
├── [otros_modulos]/
│   └── ...                 # Futuros módulos (Sociales, Autonomía)
├── assets/                 # Recursos generales (CSS, JS, íconos)
├── index.html              # Pantalla principal / Dashboard
└── README.md               # Este archivo
```

---

## 🚀 Cómo Empezar (Uso Local)

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/Suarezsh/yachay-tea.git
   cd yachay-tea
   ```

2. **Abrir el proyecto**
   Abre el archivo `index.html` directamente en tu navegador.

3. **Configurar la IA (opcional)**
   Para usar el chat en `ia/index.html`, agrega tu clave de Gemini API:

   ```javascript
   const GEMINI_API_KEY = 'TU_CLAVE_API_AQUI';
   ```

   > ⚠️ **Advertencia de seguridad:**  
   > No publiques tu clave API en el frontend. Usa un backend seguro (Node.js, Python, etc.) para entornos de producción.

---

## 🧩 Módulos Implementados (Parcial)

| Módulo | Enfoque | Estado | Dependencia |
| :------ | :-------- | :-------- | :------------ |
| **Vocabulario** | Identificación léxica y función (Animales, Sentidos, Emociones). | ✅ Completo | Offline |
| **Atención** | Seguimiento visual y concentración. | ✅ Estructurado | Offline |
| **Yachay TEA AI** | Asesoramiento especializado en TEA. | ✅ Funcional | Online (Gemini API) |
| **Habilidades Sociales** | Lectura emocional e interacción. | 🚧 En desarrollo | Offline |

---

## 🤝 Contribuciones

¡Tu ayuda es bienvenida!  
Si eres desarrollador, pedagogo o terapeuta y deseas contribuir:

1. Haz un **fork** del repositorio.
2. Crea una rama:  
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```
3. Implementa tus cambios y haz *commit*:  
   ```bash
   git commit -m "feat: Añadir juego de clasificación"
   ```
4. Envía tus cambios:  
   ```bash
   git push origin feature/nueva-funcionalidad
   ```
5. Crea un **Pull Request** detallado.

---

## 📄 Licencia

Este proyecto es de codgo abierto :)

---

## 👨‍💻 Contacto

**Desarrollado por:** [Suárezsh](https://github.com/Suarezsh)  

📧 *Yachay TEA: Tecnología y Pedagogía al servicio del espectro autista.*

---
