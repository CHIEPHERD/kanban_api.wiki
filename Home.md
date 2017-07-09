
# Routing Keys

## overview

#### Comments
- [kanban.comment.create](#1)
- [kanban.comment.show](#2)
- [kanban.comment.delete](#3)
- [kanban.comment.update](#4)

#### Project_assignments
- [kanban.project_assignment.create](#5)
- [kanban.project_assignment.update](#6)
- [kanban.project_assignment.deletes](#7)

#### Projects
- [kanban.project.create](#8)
- [kanban.project.update](#9)
- [kanban.project.states](#10)
- [kanban.project.sprint](#11)

#### Sprints
- [kanban.sprint.create](#12)
- [kanban.sprint.done](#13)
- [kanban.sprint.tasks](#14)

#### States
- [kanban.state.create](#15)
- [kanban.state.update](#16)
- [kanban.state.move](#17)
- [kanban.state.delete](#18)
- [kanban.state.tasks](#19)

#### task_assignments
- [kanban.task_assignment.create](#20)
- [kanban.task_assignment.delete](#21)

#### tasks
- [kanban.task.changes_points](#22)
- [kanban.task.comments](#23)
- [kanban.task.create](#24)
- [kanban.task.move](#25)
- [kanban.task.update](#26)

#### users 
- [kanban.users.create](#27)
- [kanban.users.update](#28)

## Doc

### <a name="1">kanban.comment.create</a>
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
  message: 'project'
}
```
### <a name="2">kanban.comment.show</a>
```yaml
{
  uuid: ''
}
```
### <a name="3">kanban.comment.delete</a>
```yaml
{
  uuid: ''
}
```
### <a name="1">kanban.comment.update</a>
Create a project and add a user to it as a Lead.
```yaml
{
  uuid: ''
  message: 'some message'
}
```

### <a name="5">kanban.project_assignment.create</a>
```yaml
{
  projectUuid: ''
  email: ''
}
```

### <a name="6">kanban.project_assignment.update</a>
```yaml
{
  uuid: ''
  projectUuid: ''
}
```

### <a name="7">kanban.project_assignment.delete</a>
```yaml
{
  uuid: ''
}
```
### <a name="8">kanban.project.create</a>
Create a project and add a user to it as a Lead.
```yaml
{
  uuid: ''
  name: 'Chiepherd'
  label: 'project'
}
```
### <a name="9">kanban.project.update</a>
```yaml
{
  uuid: ''
  name: 'Chiepherd'
}
```

### <a name="10">kanban.project.states</a>
```yaml
{
  projectUuid: ''
}
```
### <a name="11">kanban.project.sprint</a>
```nothing yet
```
#### Sprints
### <a name="12">kanban.sprint.create</a>
```yaml
{
  projectUuid: ''
  tasks: ['uuid1', 'uuid2',...]
}
```
### <a name="13">kanban.sprint.done</a>
```yaml
{
  uuid: ''
}
```

#### States

### <a name="15">kanban.state.create</a>
```yaml
{
  projectUuid: ''
  level: [0-9]+
  name: 'Chiepherd'
}
```

### <a name="16">kanban.state.update</a>
```yaml
{
  uuid: ''
  name: 'Chiepherd'
}
```
### <a name="17">kanban.state.move</a>
```yaml
{
  uuid: ''
  level: [0-9]+
  name: 'name of state'
  label: 'project'
}
```
### <a name="18">kanban.state.delete</a>
```yaml
{
  uuid: ''
}
```
### <a name="19">kanban.state.tasks</a>
```yaml
{
  uuid: ''
  stateUuid: ''
}
```

#### task_assignments
### <a name="20">kanban.task_assignment.create</a>
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```
### <a name="21">kanban.task_assignment.delete</a>
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```

#### tasks
### <a name="22">kanban.task.changes_points</a>
```yaml
{
  uuid: ''
  points: [0-9]+
}
```

### <a name="23">kanban.task.comments</a>
```yaml
{
  TaskUuid: ''
}
```

### <a name="24">kanban.task.create</a>
```yaml
{
  ancestorUuid: ''
  projectUuid: ''
  uuid: ''
  title: ''
  description: ''
  label: ''
}

### <a name="25">kanban.task.move</a>
```yaml
{
  TaskUuid: ''
  stateUuid: ''
  priority: [0-9]+
}

### <a name="26">kanban.task.update</a>
```yaml
{
  uuid: ''
  title: ''
  description: ''
  ancestorId: ''
  type: ''
}
```

#### users 
- [kanban.user.create](#27)
- [kanban.user.update](#28)

### <a name="26">kanban.user.create</a>
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
}
```

### <a name="26">kanban.user.update</a>
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
  nickname: ''
}
```
