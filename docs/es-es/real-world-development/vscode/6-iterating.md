---
title: "Ejercicio 6: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisa el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario. Has utilizado el modo de agente para añadir filtros en el cliente y el servidor, el servidor MCP de Playwright para probar manualmente ese trabajo en un navegador y, después, un agente personalizado para implementar funcionalidades de accesibilidad —controles para los modos de alto contraste y claro—, y has guiado la sesión en curso para ampliar el trabajo. Ahora toca publicar ese trabajo local y revisarlo como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al incorporar IA generativa. Aun así, es necesario revisar de verdad todo lo que produce Copilot. Con esto en mente, enviaremos los cambios de accesibilidad desde el codespace, abriremos una solicitud de incorporación de cambios y revisaremos los diffs antes de involucrar al resto del equipo.

## Publica las funcionalidades de accesibilidad

Los controles de alto contraste y modo claro que implementaste con el agente personalizado de accesibilidad en los [ejercicios 4][exercise-4] y [5][exercise-5] están en tu codespace como cambios confirmados mediante commits. Vamos a enviarlos a una rama y a abrir una solicitud de incorporación de cambios para que el resto del equipo pueda revisarlos.

1. Vuelve a tu codespace.
2. Abre la vista **Source Control** en VS Code.
3. Confirma que tus cambios de accesibilidad están confirmados. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code te ofrecerá abrir la rama nueva en github.com. Acepta el aviso o ve manualmente al repositorio y selecciona **Compare & pull request** en el aviso de la rama.
6. Escribe un título claro, por ejemplo, `Add high-contrast and light-mode toggles`, y una descripción breve que resuma qué se ha hecho y por qué.
7. Selecciona **Create pull request**.
8. Una vez abierta la PR, selecciona la pestaña **Files changed** para revisar el trabajo de principio a fin. Presta especial atención a:
   - los componentes de la interfaz para alternar entre los modos;
   - el uso del almacenamiento local para conservar las preferencias del usuario;
   - los cambios de CSS o de estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación con el teclado, etc.);
   - cualquier código JavaScript/TypeScript que gestione el cambio de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían superarse.

> [!TIP]
> ¿Quieres una segunda opinión sobre el trabajo de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele, por ejemplo, «revisa esta PR para detectar otros problemas de WCAG» o «sugiere mejoras para la navegación con el teclado». Copilot iniciará una sesión nueva para atender el comentario.

## Ejercicio opcional: sigue explorando en local

Trabajar de forma iterativa con un agente en el IDE es una habilidad que solo se desarrolla con la práctica. Puedes probar estas ideas en futuras sesiones desde VS Code:

- añadir un formulario de interés para patrocinadores en la página de detalles del juego;
- implementar la paginación en la página con la lista de juegos;
- añadir validación de entradas y manejo de errores a las funciones de acceso a datos de `src/lib/`;
- ampliar el alcance del agente de accesibilidad; por ejemplo, auditar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el itinerario de VS Code. En este laboratorio:

- **Has utilizado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor Playwright MCP y has dejado que Copilot controle un navegador para comprobar la funcionalidad de filtrado antes de abrir una solicitud de incorporación de cambios.
- **Has guiado el modo de agente para realizar cambios coordinados en varias capas.** En una sola sesión, has añadido una funcionalidad de filtrado que afecta al cliente, al servidor y a las pruebas.
- **Has utilizado un agente personalizado.** Has seleccionado en el selector de agentes el agente personalizado especializado en accesibilidad y has visto cómo implementaba un modo de alto contraste para el repositorio.
- **Has gestionado y guiado una sesión de agente.** Has revisado los cambios propuestos en línea, aceptado los que querías y ampliado la sesión con una solicitud de seguimiento para añadir el modo claro.
- **Has cerrado el ciclo con una solicitud de incorporación de cambios.** Has publicado tu trabajo local y lo has revisado de principio a fin, como lo haría tu equipo.

## Revisión y siguientes pasos

Aquí termina el itinerario obligatorio de VS Code. Puedes detenerte aquí: ya has completado el taller.

Si quieres ampliar tu experiencia con las capacidades de agentes de Copilot, los demás itinerarios incluyen escenarios relacionados en distintos entornos:

- 💻 **[Itinerario de CLI](../../cli/)**: entrega desde el terminal dos cambios revisados con los modos Plan y Autopilot, las habilidades de agente, un agente de QA personalizado, Playwright MCP, Agent Merge y los traspasos con reconocimiento del contexto.
- ☁️ **[Itinerario del agente en la nube](../../cloud/)**: céntrate en asignar incidencias al agente en la nube, supervisar sesiones desde la página de agentes e iterar de forma asíncrona sobre solicitudes de incorporación de cambios.

También puedes seguir desarrollando lo que empezaste. [awesome-copilot][awesome-copilot] es una buena fuente de archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como ampliación opcional, [Opcional: Incorporar Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, implementar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
