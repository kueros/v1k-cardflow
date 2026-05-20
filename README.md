# 💳 CardFlow: Advanced Credit Card & Installment Tracker

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

CardFlow es una aplicación web independiente (SPA) especializada exclusivamente en el seguimiento exhaustivo de consumos con tarjetas de crédito, previsión de deudas y conciliación de resúmenes bancarios.

> **💡 Contexto de Microservicios:** CardFlow nació como un "spin-off" del proyecto [FinanceFlow](URL_DE_TU_REPO_FINANCEFLOW). Al notar que la lógica del cálculo de cuotas y previsiones a futuro requería su propio espacio vital, decidí separar los dominios para evitar el acoplamiento y escalar ambas aplicaciones de forma segura e independiente.

## 🚀 Características Principales (Features)

* **Dashboard Multi-Tarjeta:** Gestión en paralelo de hasta 4 tarjetas de crédito independientes, cada una con su propio entorno y cálculos aislados (evitando el colapso visual en grillas de 1 columna).
* **Inteligencia Financiera (Forecasting):** Sistema que detecta automáticamente gastos de pago único y visualiza el estado de las cuotas. Genera un "Arqueo de Previsión" que calcula la deuda inicial del mes siguiente.
* **Conciliación Bancaria ("Tildeo"):** Propiedad reactiva de conciliación (`isReconciled`) que permite marcar mediante un checkbox cada movimiento validado frente al resumen oficial del banco.
* **Categorización Estricta:** Integración de un CRUD de configuración de categorías para segmentar el tipo de consumo.
* **Cambio de Mes Inteligente:** Botón de cierre de ciclo que depura automáticamente las cuotas finalizadas, incrementa el número de las cuotas activas y prepara el entorno para el siguiente resumen sin perder datos históricos.
* **Exportación CSV:** Backup local de todos los consumos exportables a formato compatible con Google Sheets / Excel.

## 🛠️ Stack Tecnológico

* **Core:** React.js + TypeScript.
* **Herramientas de Construcción:** Vite.
* **Estilos y UI:** Tailwind CSS v3, diseño responsivo, Dark Mode enfocado en Fintech.
* **Persistencia:** Browser `localStorage` (sin dependencias externas).

## ⚙️ Instalación y Uso Local

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/cardflow.git](https://github.com/tu-usuario/cardflow.git)
