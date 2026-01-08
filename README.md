# 🌦️ AI Automation: Sistema de Alerta del Clima 

Este repositorio contiene un flujo de trabajo (workflow) desarrollado en **n8n** para la gestión automatizada de actualización del clima.

## 🚀 Funcionalidades
* **Trigger:** Ejecución programada (**Schedule**) para reportes matutinos automáticos sin intervención humana.
* **Integración de API:** Conexión en tiempo real con **Open-Meteo API** para la obtención de datos.
* **Lógica de Decisión:** Implementación de un nodo **Switch** para segmentar alertas en 3 rangos térmicos (Frío, Templado y Calor).
* **Procesamiento de Datos:** Uso de nodos **Date & Time** y **Edit Fields** para normalizar JSON y personalizar mensajes con la fecha actual.
* **Canal de Notificación:** Alertas instantáneas enviadas a través de un **Telegram Bot** dedicado.

## 🛠️ Stack 
* **Plataforma:** n8n 
* **Lenguaje de Intercambio:** JSON
* **Protocolos:** HTTP (REST API), Webhooks
* **Notificación:** Telegram API

## 📋 Buenas Prácticas Aplicadas
* **Seguridad:** Gestión de credenciales mediante el motor nativo de n8n.
* **Escalabilidad:** Permite añadir nuevas condiciones climáticas fácilmente.
* **Mantenibilidad:** Documentación clara de nodos y flujo de datos persistente.
