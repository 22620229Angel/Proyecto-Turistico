# Guía de Sprint Planning - Proyecto Turístico Tlaxiaco

## ¿Qué es un Sprint?
Un Sprint es un período de tiempo fijo (generalmente 2 semanas) durante el cual se crea un incremento de producto "Terminado" y utilizable.

## Metodología Scrum

### Roles
- **Product Owner**: Define y prioriza el backlog
- **Scrum Master**: Facilita el proceso y elimina impedimentos
- **Development Team**: Equipo que desarrolla el producto

### Ceremonias del Sprint

#### 1. Sprint Planning (Inicio del Sprint)
**Duración**: 2-4 horas  
**Objetivo**: Definir qué se construirá en el sprint

**Actividades**:
- Revisar el Product Backlog
- Seleccionar historias de usuario para el sprint
- Definir el objetivo del sprint
- Estimar y crear tareas
- Crear el Sprint Backlog

#### 2. Daily Standup (Diario)
**Duración**: 15 minutos  
**Objetivo**: Sincronizar al equipo

**Preguntas**:
- ¿Qué hice ayer?
- ¿Qué haré hoy?
- ¿Tengo algún impedimento?

#### 3. Sprint Review (Fin del Sprint)
**Duración**: 1-2 horas  
**Objetivo**: Demostrar el trabajo completado

**Actividades**:
- Presentar el incremento de producto
- Recoger feedback de stakeholders
- Actualizar el Product Backlog

#### 4. Sprint Retrospective (Fin del Sprint)
**Duración**: 1-2 horas  
**Objetivo**: Mejorar el proceso

**Preguntas**:
- ¿Qué fue bien?
- ¿Qué no fue bien?
- ¿Qué podemos mejorar?
- ¿Qué acciones tomaremos?

## Artefactos

### Product Backlog
Lista priorizada de todas las funcionalidades deseadas para el producto.

### Sprint Backlog
Conjunto de elementos del Product Backlog seleccionados para el sprint, más un plan para entregar el incremento.

### Incremento
La suma de todos los elementos del Product Backlog completados durante un sprint y todos los sprints anteriores.

## Estructura de Historias de Usuario

```
Como [tipo de usuario]
Quiero [realizar alguna acción]
Para [obtener algún beneficio]

Criterios de Aceptación:
- [ ] Criterio 1
- [ ] Criterio 2
- [ ] Criterio 3
```

## Estimación de Historias

### Escala de Fibonacci
1, 2, 3, 5, 8, 13, 21, 34...

### Referencia de Puntos
- **1 punto**: Tarea muy simple (1-2 horas)
- **3 puntos**: Tarea pequeña (medio día)
- **5 puntos**: Tarea mediana (1 día)
- **8 puntos**: Tarea grande (2 días)
- **13 puntos**: Tarea muy grande (3-4 días)
- **21+**: Considerar dividir en historias más pequeñas

## Definition of Done (DoD)

Una historia se considera terminada cuando:
- ✅ El código está escrito y probado
- ✅ Pasa todas las pruebas
- ✅ La documentación está actualizada
- ✅ El código está revisado
- ✅ Los cambios están integrados
- ✅ Cumple todos los criterios de aceptación

## Velocity

La velocidad es la cantidad de trabajo que un equipo puede completar durante un sprint, medida en puntos de historia.

**Cálculo**: Suma de puntos de todas las historias completadas en el sprint

**Uso**: Ayuda a planificar futuros sprints

## Burndown Chart

Gráfico que muestra el trabajo restante a lo largo del tiempo durante un sprint.

- **Eje Y**: Puntos de historia restantes
- **Eje X**: Días del sprint
- **Línea ideal**: Decremento lineal del trabajo
- **Línea real**: Progreso actual del equipo

## Mejores Prácticas

1. **Mantener sprints de duración fija**: No extender ni acortar sprints
2. **No agregar trabajo durante el sprint**: El Sprint Backlog es cerrado
3. **Hacer Daily Standups efectivos**: Breves y al punto
4. **Terminar historias antes de comenzar nuevas**: Enfoque en completar
5. **Actualizar el tablero diariamente**: Transparencia del progreso
6. **Celebrar los logros**: Reconocer el trabajo del equipo
7. **Aprender de las retrospectivas**: Implementar mejoras continuas

## Herramientas Recomendadas

- **Tablero Kanban**: Trello, Jira, GitHub Projects
- **Burndown Charts**: Excel, Google Sheets, Jira
- **Comunicación**: Slack, Microsoft Teams
- **Documentación**: Confluence, Notion, GitHub Wiki
- **Control de versiones**: Git, GitHub

## Referencias

- [Scrum Guide](https://scrumguides.org/)
- [Agile Manifesto](https://agilemanifesto.org/)
- [Planning Poker](https://www.planningpoker.com/)

---

**Última actualización**: 04 de febrero de 2026
