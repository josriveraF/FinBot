# MiAsesor Financiero FinBot 🤖💰

Plataforma EdTech de educación financiera con simulador interactivo y chatbot IA, diseñada para el mercado chileno.

## 🚀 Demo

Abre `dashboard.html` en cualquier navegador moderno. No requiere instalación ni servidor.

## 📂 Estructura del Proyecto

```
MiAsesorFinanciero/
├── dashboard.html              # Página principal (Landing Page)
├── simulador.html              # Simulador Financiero Interactivo
├── preguntas-frecuentes.html   # Centro de Ayuda / FAQ
├── css/
│   ├── style.css               # Estilos del simulador
│   ├── estilos.css             # Estilos del dashboard
│   └── estilos2.css            # Estilos complementarios
├── js/
│   ├── chat-bot.js             # Motor IA del Chatbot (v5.0 - Data embebida)
│   ├── app.js                  # Lógica de interfaz del simulador
│   ├── engine.js               # Motor de estado financiero
│   ├── real_events.js          # Base de datos de eventos adaptativos
│   └── events.js               # Eventos base del simulador
├── assets/
│   ├── fin_robot.png           # Robot Ejecutivo (Pixel Art)
│   ├── character.png           # Personaje alternativo
│   ├── financial-services-chatbot.jpg
│   └── fondo.avif              # Fondo del dashboard
├── data/                       # Datasets JSON de referencia
│   ├── Articulo_26_bis.json
│   ├── Articulo_59_del_codigo_tributario.json
│   ├── Articulo_60_quinquies.json
│   ├── Articulo_155_tributario.json
│   ├── Data_agente_tributario.json
│   ├── Derechos_contribuyentes.json
│   ├── Ley_21210.json
│   ├── Ley_21713.json
│   ├── Ley_modificaciones_21713.json
│   ├── Tributario_codigo_64.json
│   ├── sii_normativa_jurisprudencia.json
│   └── data_financiera_2026.json
├── .gitignore
└── README.md
```

## 🧠 Módulos Principales

### 1. Simulador Financiero
- Roles: **Persona Natural**, **Emprendedor**, **Empresa**
- 3 niveles de dificultad adaptativos
- Configuración de Capital Inicial + Aporte Mensual
- Gráficos de progreso cada 3 rondas (Chart.js)
- Robot Ejecutivo animado como guía visual

### 2. Chatbot IA (v5.0)
Base de conocimiento embebida que cubre:
- **Leyes Tributarias:** 21.713, 21.210, Código Tributario
- **Fondos:** Mutuos (CMF Tipo 1-5), Inversión, AGF Ranking 2026
- **AFP:** Multifondos A/C/E con rentabilidades 2026
- **Beneficios:** Art. 57 LIR, Art. 108 LIR, APV Régimen A/B
- **DICOM:** Guía completa, derechos Ley 20.575
- **SFA:** Sistema de Finanzas Abiertas, Ley Fintech 21.521
- **Operación Renta 2026:** Obligaciones y montos
- **Iniciación de Pagos (IP):** Pagos cuenta a cuenta

### 3. Dashboard Landing
- Diseño premium con gradientes dinámicos
- Sección de capacidades interactiva
- Chat de demostración integrado

## 🛠️ Tecnologías

- **HTML5 + CSS3 + Vanilla JS** (Zero Dependencies para portabilidad)
- **Chart.js** (CDN) para gráficos
- **Tailwind CSS** (CDN) solo en dashboard y FAQ
- **Font Awesome** (CDN) para íconos

## 📊 Data Financiera Integrada

| Fuente | Contenido |
|--------|-----------|
| CMF Chile | Clasificación de fondos, regulación |
| SII | Leyes tributarias, circulares, normativa |
| BCN | Textos legales actualizados |
| Ranking AGF 2026 | BTG Pactual, BICE, Bci |
| AFP 2026 | Rentabilidades reales multifondos |

## 📝 Licencia

Proyecto educativo - Uso académico y de demostración.

---
*Versión 10.0 - Mayo 2026*
