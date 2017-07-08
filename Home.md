# Routing Keys

## overview

#### Comments
- [kanban.comment.create](#1)
- [kanban.comment.show](#3)
- [kanban.comment.delete](#2)
- [kanban.comment.update](#4)

#### Project_assignments
- [kanban.project_assignment.create](#1)
- [kanban.project_assignment.update](#2)
- [kanban.project_assignment.deletes](#3)

#### Projects
- [kanban.project.create](#1)
- [kanban.project.update](#2)
- [kanban.project.states](#3)
- [kanban.project.sprint](#4)

#### Sprints
- [kanban.sprint.create](#1)
- [kanban.sprint.done](#2)
- [kanban.sprint.tasks](#4)

#### States
- [kanban.state.create](#1)
- [kanban.state.update](#2)
- [kanban.state.move](#3)
- [kanban.state.delete](#4)
- [kanban.state.tasks](#3)

#### task_assignments
- [kanban.task_assignment.create](#1)
- [kanban.task_assignment.delete](#2)

#### tasks
- [kanban.task.changes_points](#1)
- [kanban.task.comments](#2)
- [kanban.task.create](#3)
- [kanban.task.move](#4)
- [kanban.task.update](#4)

#### users 
- [kanban.users.create](#1)
- [kanban.users.update](#2)

## Doc
### <a name="1">chiepherd.project.create</a>
Create a project and add a user to it as a Lead.
```yaml
{
  name: 'Chiepherd'
  label: 'project'
  description: '...description...'
  email: 'email@test.fr'
}
```

