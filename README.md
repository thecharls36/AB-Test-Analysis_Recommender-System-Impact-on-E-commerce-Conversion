# A/B Test Analysis: Recommender System Impact on E-commerce Conversion

## Descripción del Proyecto
Análisis completo de una prueba A/B para evaluar el impacto de un sistema de recomendaciones mejorado en el embudo de conversión de una tienda en línea internacional. La prueba se ejecutó del 7 de diciembre de 2020 al 1 de enero de 2021, midiendo mejoras en las etapas `product_page → product_cart → purchase`.

## Contexto del Negocio
- **Nombre de la prueba:** `recommender_system_test`
- **Grupos:** A (control) vs. B (nuevo embudo con sistema de recomendaciones mejorado)
- **Audiencia:** 15% de nuevos usuarios de la región UE
- **Período de inscripción:** 7-21 de diciembre de 2020
- **Período de seguimiento:** Hasta el 1 de enero de 2021
- **Muestra objetivo:** 6,000 usuarios
- **Muestra obtenida:** 3,675 usuarios
- **Resultado esperado:** Al menos 10% de aumento en cada etapa del embudo

## Objetivos del Análisis
1. Validar la correcta ejecución de la prueba A/B
2. Evaluar el impacto del sistema de recomendaciones mejorado en la conversión
3. Determinar si se alcanzó el objetivo de +10% de mejora en cada etapa del embudo
4. Identificar posibles problemas en el diseño o ejecución del experimento

## Datasets
1. **ab_project_marketing_events_us.csv**: Calendario de eventos de marketing 2020
   - `name`: Nombre del evento
   - `regions`: Regiones donde se ejecutó
   - `start_dt`: Fecha de inicio
   - `finish_dt`: Fecha de finalización

2. **final_ab_new_users_upd_us.csv**: Usuarios registrados del 7 al 21 de diciembre 2020
   - `user_id`: Identificador único
   - `first_date`: Fecha de registro
   - `region`: Región del usuario
   - `device`: Dispositivo utilizado

3. **final_ab_events_upd_us.csv**: Eventos de usuarios del 7 diciembre 2020 al 1 enero 2021
   - `user_id`: Identificador único
   - `event_dt`: Fecha y hora del evento
   - `event_name`: Tipo de evento (login, product_page, product_cart, purchase)
   - `details`: Monto total en USD (solo para eventos purchase)

4. **final_ab_participants_upd_us.csv**: Participantes de la prueba A/B
   - `user_id`: Identificador único
   - `ab_test`: Nombre de la prueba
   - `group`: Grupo de prueba (A o B)
