---
slug: es-es/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** incorpora GitHub Copilot al editor de código que ya usas. En Visual Studio Code y GitHub Codespaces, trabajarás con Copilot Chat en modo de agente, conectarás herramientas externas mediante MCP y usarás agentes personalizados, todo sin salir del IDE. Copilot tendrá acceso a tus archivos, al terminal y a los problemas.

Empezarás añadiendo instrucciones personalizadas y observando cómo las sigue Copilot. Después, usarás el modo de agente para crear una función de filtrado que afecta a la interfaz, la capa de datos y las pruebas. A continuación, conectarás el servidor Playwright MCP y dejarás que Copilot use un navegador para probar la funcionalidad antes de abrir una solicitud de incorporación de cambios. Por último, revisarás y usarás un agente personalizado de accesibilidad y supervisarás, orientarás e iterarás sobre los cambios de Copilot sin salir del editor.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y Codespace |
| [1. Instrucciones personalizadas][ex1] | Contexto | Añade y verifica instrucciones personalizadas en VS Code |
| [2. Modo de agente][ex2] | Generación de código | Crea una función de filtrado con el modo de agente |
| [3. MCP con Playwright][ex3] | Herramientas externas | Prueba la funcionalidad en un navegador con el servidor Playwright MCP |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revisa y usa agentes personalizados |
| [5. Gestionar agentes][ex5] | Supervisión | Supervisa y orienta las sesiones de los agentes |
| [6. Iterar][ex6] | Revisión | Revisa el trabajo de Copilot en local y elige los siguientes pasos |
| [Opcional: incorporar Foundry][foundry-toolkit] | Agentes de IA | Prepara un modelo, despliega un agente y conéctalo al sitio en tres módulos con VS Code y Foundry Toolkit |

## Requisitos previos

Antes de participar en este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Acceso a GitHub Codespaces

> [!TIP]
> ¿No tienes un plan de pago? El alumnado que verifique su condición puede obtener GitHub Copilot gratis mediante [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y las funciones de Copilot CLI que se usan en este taller, así que podrás completar todas las modalidades.

[callout-student-plan-education]: https://github.com/education/students

## Empezar

**[Empieza con el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
