---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, autoriza Agent Merge solo tras la revisión."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones y de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es hora de revisarlos juntos y abrir un pull request. Ya has fusionado personalmente el pull request (PR) de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la actualización de la habilidad y el agente de QA en varios PR. Para simplificar el taller, has mantenido todo el flujo de filtrado y calidad en una sola sesión y rama, y lo incluirás en un único PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás el PR completo de la funcionalidad y las pruebas de verificación.
- autorizarás Agent Merge solo después de la revisión y confirmarás que el PR se ha fusionado.

## Escenario

A lo largo del flujo de filtrado has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante del PR y mantener bajo el control del desarrollador la autorización de la fusión.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar un pull request desde la aplicación GitHub Copilot. Cuando lo activas, la sesión de la aplicación lee el PR y resuelve los bloqueos: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y vuelve a aplicar los cambios cuando sea necesario. Después, fusiona el PR en cuanto GitHub lo permite. Se ejecuta en segundo plano, continúa aunque reinicies la aplicación y se desactiva cuando se fusiona el PR.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esa tarea, pero su capacidad para editar código y fusionarlo sigue requiriendo tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de concederle permiso para fusionar.

## Usa Agent Merge para gestionar el PR

Ya has creado y revisado el código. Ahora deja que Agent Merge gestione el proceso del PR.

1. Usa el selector de agentes para elegir **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable no lo inicia por sí solo.

Se iniciará el proceso de Agent Merge. El agente:

- creará el pull request con un título y una descripción.
- si has iniciado la sesión desde una incidencia, la mencionará en el cuerpo de la descripción.
- volverá a aplicar los cambios o resolverá posibles conflictos con la rama de destino.
- supervisará CI para confirmar que se superan todas las comprobaciones.
- supervisará el PR para detectar comentarios de otros desarrolladores o de la revisión de código de Copilot, y actualizará el código para resolverlos.
- opcionalmente, fusionará el PR cuando todo se haya completado correctamente.

Dejaremos que Agent Merge también fusione el PR cuando se hayan superado todas las comprobaciones.

5. Revisa el diff del PR y las pruebas de verificación antes de conceder permiso para fusionar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Confirma que **Merge pull request** está marcado.
8. Pide explícitamente al agente que fusione el PR:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el progreso y resuelve los bloqueos que indique. Antes de continuar, confirma que el estado del PR es **Merged**. Tener habilitado el permiso de fusión o un agente en ejecución no confirma que la fusión haya terminado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: la generación de código, las pruebas y la validación y, ahora, el proceso del pull request. En concreto:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- has inspeccionado el PR completo de la funcionalidad y las pruebas de verificación.
- has autorizado Agent Merge solo después de revisar el trabajo y has confirmado que el PR se ha fusionado.

A continuación, [usarás un canvas existente y crearás uno de clasificación][next-lesson] para explorar una forma más completa de inspeccionar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y pull requests con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
