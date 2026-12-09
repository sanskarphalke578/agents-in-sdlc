---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, autoriza Agent Merge solo tras revisarlo todo."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones y de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlo todo y abrir una solicitud de incorporación de cambios. Tú combinaste la PR de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la actualización de la habilidad y el agente de QA en varias PR. Para simplificar el taller, has mantenido todo el flujo de filtrado y calidad en una sola sesión y rama.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de una PR.
- inspeccionarás la PR completa de la funcionalidad y las pruebas de validación.
- autorizarás Agent Merge solo después de revisarlo todo y confirmarás que la PR se ha combinado.

## Escenario

A lo largo del flujo de filtrado, has usado Copilot para planificar, implementar y validar una funcionalidad. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR sin quitar al desarrollador el control de la autorización para combinarla.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Al activarlo, la sesión de la aplicación lee la PR y resuelve los problemas que impiden combinarla: corrige las comprobaciones de integración continua (CI) que fallan, responde a los comentarios de revisión y vuelve a aplicar los cambios cuando sea necesario. La combina en cuanto GitHub lo permite. El proceso se ejecuta en segundo plano, continúa aunque reinicies la aplicación y se desactiva cuando se combina la PR.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esa tarea, pero todavía necesita tu autorización explícita para editar código y combinar la PR. Revisa las acciones que se le permiten y el trabajo realizado antes de concederle permiso para combinar.

## Usa Agent Merge para gestionar la PR

Ya has creado y revisado el código. Ahora permitirás que Agent Merge gestione el proceso de la PR.

1. Usa el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción en el menú desplegable no lo inicia por sí solo.

Se inicia el proceso de Agent Merge. El agente:

- creará la solicitud de incorporación de cambios con un título y una descripción.
- incluirá en el cuerpo de la descripción una referencia a la incidencia relacionada si iniciaste la sesión desde una.
- volverá a aplicar los cambios o resolverá posibles conflictos de combinación con la rama de destino.
- supervisará el proceso de CI para asegurarse de que se superen todas las comprobaciones.
- supervisará la PR para detectar comentarios de otros desarrolladores o de la revisión de código de Copilot, y actualizará los cambios para resolverlos.
- podrá combinar automáticamente la PR cuando todo se haya completado correctamente.

Permitiremos que Agent Merge combine la PR cuando se hayan superado todas las comprobaciones.

5. Revisa la diferencia de la PR y las pruebas de validación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** tenga una marca.
8. Pide explícitamente al agente que combine la PR:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el progreso y resuelve los bloqueos que indique el agente. Confirma que el estado de la PR es **Merged** antes de continuar; tener habilitado el permiso de combinación o un agente en ejecución no confirma que se haya completado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y pasos siguientes

Has automatizado varios pasos del desarrollo: generar código, probarlo y validarlo, y gestionar las solicitudes de incorporación de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de una PR.
- has inspeccionado la PR completa de la funcionalidad y las pruebas de validación.
- has autorizado Agent Merge solo después de la revisión y confirmado que la PR se ha combinado.

A continuación, [usarás un lienzo existente y crearás otro para clasificar incidencias][next-lesson]. Explorarás una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
