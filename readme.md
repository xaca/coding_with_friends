# Coding with Friends - Comunidad

Repositorio informativo sobre los eventos de la comunidad coding with friends de la Universidad Pontificia Bolivariana

Para hacer el despliegue, correr el comando

```bash
npm run cwf
```

## Publicar eventos en la agenda

La sección [Eventos](https://codingwithfriends.club/#/eventos) se alimenta de `public/eventos.json`.
Para publicar un evento basta con agregar un objeto a ese archivo; la página separa sola
los **próximos** de los **pasados** según la fecha y hora de finalización.

```json
{
    "id": 7,
    "etiqueta": "PRESENCIAL · UPB",
    "titulo": "Nombre del evento",
    "facilitador": "Nombre del speaker",
    "rol": "Cargo del speaker",
    "lugar": "Auditorio Ignacio Viera, bloque 10",
    "direccion": "UPB, Medellín",
    "fecha": "2026-12-03",
    "horaInicio": "17:00",
    "horaFin": "20:00",
    "tipo": "presencial",
    "enlace": "https://enlace-de-registro",
    "textoBoton": "Registrarme"
}
```

- `fecha` va en formato `AAAA-MM-DD` y las horas en formato 24 h (`HH:MM`).
- Campos opcionales: `facilitador`, `rol`, `lugar`, `direccion`, `horaFin`, `enlace`, `textoBoton`.
- `tipo` puede ser `online` o `presencial`. Si no hay `textoBoton`, se usa "Mirar online" o "Registrarme".

## Torneos estudiantiles (página Deportes)

La página [Deportes](https://codingwithfriends.club/#/deportes) muestra los torneos de voleibol y baloncesto de la comunidad.
Todo se alimenta de `public/torneos.json`: el organizador solo registra los equipos y los marcadores, y la página calcula sola:

- **Tabla de posiciones** de la fase de grupos, con los puntos oficiales de cada deporte (voleibol FIVB: 3 por ganar 3-0 o 3-1, 2 por ganar 3-2 y 1 por perder 2-3; baloncesto FIBA: 2 por victoria y 1 por derrota). Desempata por victorias y diferencia.
- **Fase final** (semifinales y final) y el **campeón**.
- **Calendario** de próximos partidos y resultados.

```json
{
    "id": "voleibol-2026-2",
    "nombre": "Interfacultades CWF de Voleibol 2026-2",
    "deporte": "voleibol",
    "lugar": "Coliseo UPB, bloque 21",
    "equipos": [
        { "id": "sistemas", "nombre": "Ing. de Sistemas", "color": "#6CA300" }
    ],
    "partidos": [
        { "id": 1, "fase": "grupos", "fecha": "2026-10-27", "hora": "17:00", "local": "sistemas", "visitante": "diseno", "marcador": [3, 1] },
        { "id": 9, "fase": "final", "fecha": "2026-11-24", "hora": "17:30" }
    ]
}
```

- `deporte`: `voleibol` o `baloncesto`. `fase`: `grupos`, `semifinal` o `final`.
- `marcador` va en sets para voleibol y en puntos para baloncesto. Un partido sin `marcador` aparece como próximo.
- Los equipos de semifinal y final se escriben cuando se conocen; mientras tanto se muestran como "Por definir".

## Mensaje para compartir en WhatsApp

(◕‿◕) ℂ𝕠𝕕𝕚𝕟𝕘 𝕨𝕚𝕥𝕙 𝕗𝕣𝕚𝕖𝕟𝕕𝕤 (•◡•)

🎃 *Última charla del 2025* 🎃

👨‍💻 *Construyendo Full-Stack con Cursor: Un Nuevo Paradigma de Colaboración con tu Agente de Código*

🎤 *Speaker:* Alonso Suarez 

En esta charla/demo compartiré cómo he estado usando Cursor como entorno principal para desarrollar aplicaciones full-stack. Durante los últimos 6 meses he reescrito proyectos completos mientras aprendía a acelerar el ciclo de feedback del agente para que trabaje de forma más autónoma y eficiente. Verás en vivo cómo estructuro un flujo de trabajo con que va más allá del autocomplete, y cerraré con 3 aprendizajes clave sobre por qué este enfoque realmente funciona. 🌟

👻 *Presencial, para todo público* 👻

🗓️ *Fecha:* 23 de octubre
⏰ *Hora:* 17:00 - 20:00
🌐 *Website:* https://www.codingwithfriends.club
📍 *Lugar:* Auditorio Ignacio Viera, bloque 10, UPB.

¡Te invitamos a un nuevo evento! Participa de un evento de tecnología con contenido interesante y de vanguardia.

## Salidas a cine

(◕‿◕) ℂ𝕠𝕕𝕚𝕟𝕘 𝕨𝕚𝕥𝕙 𝕗𝕣𝕚𝕖𝕟𝕕𝕤 (•◡•)
📽️ Película de la semana 🎉🍿🤖

Te invitamos a un nuevo evento de Coding with Friends. En esta oportunidad nos reuniremos para disfrutar del gran reestreno de un clásico de la ciencia ficción y la acción: Terminator 2: El juicio final 🎬💥🕶️

🎬 ¡No te lo pierdas! ¡Todos cordialmente invitados!
🗓️ Fecha: Martes 2 de septiembre de 2026
⏰ Hora: 6:20 p.m. (Nos encontramos en el hall a las 5:50 p.m.)
📍 Lugar: Cinermark, Centro Comercial Arkadia
🎟️ Valor boleta: $10.100 (General)
🌐 Website: https://codingwithfriends.club/#/cine

ℹ️ En nuestro sitio web encontrarás el formulario para reservar tu entrada y todos los detalles del evento. ¡Nos vemos allá! 🤖🎟️🚀

## Cursos Sapiencia - Programa ESTUD-IA

╔══════════════════════════════════════════════════════════════╗
║  (◕‿◕) ℂ𝕠𝕕𝕚𝕟𝕘 𝕨𝕚𝕥𝕙 𝕗𝕣𝕚𝕖𝕟𝕕𝕤 (•◡•)                  ╚═════════════════════════════════════════════════════════════╝

🎓✨ *¡OPORTUNIDAD ÚNICA DE FORMACIÓN GRATUITA!* ✨📚

🔥 *¡ATENCIÓN! FECHA LÍMITE: 6 DE OCTUBRE* 🔥

Te invitamos a participar en el programa ESTUD-IA de Sapiencia, donde podrás acceder a cursos 100% gratuitos en tecnología y desarrollo web.

🚀 *Cursos destacados:*
• 💻 Desarrollo Web Full Stack con React, Firebase y JavaScript
• ⚡ Lenguaje de Programación JavaScript  
• 🌐 Programación Web
• 🎨 Y muchos más...

📅 *Período:* octubre a diciembre 2025
⏰ *Horario:* Lunes a Viernes, 6:00 PM - 10:00 PM
🏫 *Modalidad:* Mixta (Presencial UPB + Telepresencial)
💰 *Costo:* 100% GRATUITO
⏰ *¡FECHA LÍMITE DE INSCRIPCIÓN: 6 DE OCTUBRE!* ⏰

🌐 *Website:* https://codingwithfriends.club/#/cursos-sapiencia
📧 *Más info:* info@sapiencia.gov.co

╔══════════════════════════════════════════════════════════════╗
║  ¡NO DEJES PASAR ESTA OPORTUNIDAD DE CRECER PROFESIONALMENTE!  ║
║                           🎯💪🚀                              ║
╚════════════════════════════════════════════════════════════╝

## HacktoberFest 2025

(◕‿◕) ℂ𝕠𝕕𝕚𝕟𝕘 𝕨𝕚𝕥𝕙 𝕗𝕣𝕚𝕖𝕟𝕕𝕤 (•◡•)

🎃 *¡HacktoberFest 2025 está aquí!* 🚀

Únete a casi 90,000 desarrolladores en todo el mundo contribuyendo a proyectos de código abierto. ¡Obtén tu insignia digital y ayuda a construir el futuro del código abierto!

🎯 *15 Desafíos de Programación* esperándote:
• Implementar Toggle de Modo Oscuro
• Corregir Problemas de Responsive Móvil
• Agregar Integración de Feed de Instagram
• Y muchos más...

🌟 *Comunidad Vibecoders* con desafíos para principiantes
📝 *Guía completa de Pull Requests* incluida
🎥 *Video tutorial detallado* paso a paso

🌐 *Website:* https://codingwithfriends.club/#/hacktoberfest
📚 *Registro:* https://hacktoberfest.com/

¡Es hora de contribuir al código abierto! 💻✨

## 📋 Progreso del Proyecto

¿Quieres ver qué se ha completado recientemente en el proyecto? Consulta nuestro [resumen de issues cerrados](RECENTLY_CLOSED.md)

## Posts para Redes Sociales

### Twitter - Cursos Sapiencia
🎓✨ ¡OPORTUNIDAD ÚNICA! ✨

Programa ESTUD-IA de @SapienciaMed ofrece cursos 100% GRATUITOS en desarrollo web con React, JavaScript y más.

🔥 FECHA LÍMITE: 6 DE OCTUBRE 🔥

📅 Oct-Dic 2025 | 🏫 UPB | 💻 Modalidad mixta

¡No dejes pasar esta oportunidad de crecer profesionalmente! 🎯💪🚀

#CodingWithFriends #Sapiencia #DesarrolloWeb #React #JavaScript #FormaciónGratuita

🌐 codingwithfriends.club/#/cursos-sapiencia

### Twitter - HacktoberFest 2025
🎃 ¡HacktoberFest 2025 está aquí! 

Únete a 90K+ desarrolladores contribuyendo al código abierto. 15 desafíos de programación, comunidad Vibecoders y guías completas.

🎯 Perfecto para principiantes y expertos
📝 Guía de Pull Requests incluida
🎥 Video tutorial paso a paso

#HacktoberFest #OpenSource #CodingWithFriends #DesarrolloWeb

🌐 codingwithfriends.club/#/hacktoberfest

## Última charla

*¡CELEBREMOS EL DÍA DE LA MUJER EN DATASOUL!* 💜🚀

Te invitamos a una edición especial de Coding with Friends para resaltar el liderazgo femenino en tecnología.

🎙 *Episodio en vivo con:* Ana Isabel Oviedo
🗓 *Fecha:* Jueves, 5 de marzo
🕔 *Hora:* 5:00 PM - 8:00 PM
📍 *Lugar:* Auditorio Ignacio Viera (Arquidiseño), UPB.

Evento presencial y abierto a todo público. ¡Ven y conectemos con el talento que transforma el futuro! 👩‍💻✨

🌐 *Regístrate aquí:*
https://codingwithfriends.club/#/charlas

## Formulario de Call for Speakers

El botón "Postula tu charla" del slider enlaza al formulario de Google Forms configurado en la constante `FORM_CHARLA_URL` de `src/components/ui/Slider/Slider.jsx`.

> **Importante:** el formulario actualmente es propiedad de una cuenta personal. Para que la comunidad y el profesor conserven acceso a las respuestas a largo plazo, se recomienda transferir la propiedad a la cuenta institucional del profesor antes de finalizar el semestre.

Pasos para transferirlo:

1. Abrir el formulario en Google Drive.
2. Compartir → Transferir propiedad.
3. Elegir la cuenta institucional del profesor y confirmar.
4. Verificar que el profesor pueda ver las respuestas.

El enlace del formulario no cambia al transferir la propiedad, por lo que `FORM_CHARLA_URL` sigue funcionando. Solo si se crea un formulario nuevo hay que actualizar esa constante.

## Recursos

- [Plantilla tabla de posiciones](https://codepen.io/xaca/pen/jbYEJL)

# TODO

- Ajustar responsive iPhone mini videos
- Revisar y ajustar diseño responsive
- Agregar una sección que se llame Instagram, con el feed de las últimas publicaciones de CWF en Instagram
- Call for speakers al correo (google forms + gap + google docs mail) 
    - Diseñar el call for speakers
    - Transferir la propiedad del formulario a la cuenta institucional del profesor
    - Progamación usando Google App Script
- Agregar traducción al inglés con [Polyglot de Airbnb](https://airbnb.io/polyglot.js/)

## Mensaje para WhatsApp - Agenda de la semana

(◕‿◕) ℂ𝕠𝕕𝕚𝕟𝕘 𝕨𝕚𝕥𝕙 𝕗𝕣𝕚𝕖𝕟𝕕𝕤 (•◡•)

📅 Agenda de la semana

🎓 Cursos Sapiencia – ¡Último día! Cierre hoy.
🌐 Website: https://codingwithfriends.club/#/cursos-sapiencia

🍿 Salida a cine – Mañana
🌐 Website: https://codingwithfriends.club/#/cine

🎃 HacktoberFest 2025 – Todo el mes
🌐 Website: https://codingwithfriends.club/#/hacktoberfest

¡Te esperamos! Comparte este mensaje y participa. 🚀