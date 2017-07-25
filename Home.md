
# Routing Keys

## overview

#### Comments
- [kanban.comment.create](#1)
- [kanban.comment.show](#2)
- [kanban.comment.delete](#3)
- [kanban.comment.update](#4)

#### Project_assignments
- [kanban.project_assignment.create.reply](#5)
- [kanban.project_assignment.update.reply](#6)
- [kanban.project_assignment.delete.reply](#7)

#### Projects
- [kanban.project.create.reply](#8)
- [kanban.project.update.reply](#9)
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
- [kanban.task.create.reply](#24)
- [kanban.task.delete.reply](#29)
- [kanban.task.move](#25)
- [kanban.task.update.reply](#26)

#### users 
- [kanban.users.create.reply](#27)
- [kanban.users.update.reply](#28)

## Doc

### <a name="1">kanban.comment.create</a>
Comment a task in the kanban
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
  message: 'project'
}
```
### <a name="2">kanban.comment.show</a>
View the selected comment
```yaml
{
  uuid: ''
}
```
### <a name="3">kanban.comment.delete</a>
Delete the selected comment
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
Answer the assignement of an user on a project through the kanban
```yaml
{
  projectUuid: ''
  email: ''
}
```

### <a name="6">kanban.project_assignment.update</a>
Answer the update of the user's assignement on a project through the kanban
```yaml
{
  uuid: ''
  projectUuid: ''
}
```

### <a name="7">kanban.project_assignment.delete.reply</a>
answer the deletion of the user's assignement on a project through the kanban
```yaml
{
  uuid: ''
}
```
### <a name="8">kanban.project.create.reply</a>
Answer the creation of a project and add a user as the Lead.
```yaml
{
  uuid: ''
  name: 'Chiepherd'
  label: 'project'
}
```
### <a name="9">kanban.project.update.reply</a>
Update a project through the kanban
```yaml
{
  uuid: ''
  name: 'Chiepherd'
}
```

### <a name="10">kanban.project.states</a>
Get states of the kanban's project
```yaml
{
  projectUuid: ''
}
```
### <a name="11">kanban.project.sprint</a>
Get the sprints of the project
```
{
  projectUuid: ''
}
```
#### Sprints
### <a name="12">kanban.sprint.create</a>
Create a new sprint with all these tasks
```yaml
{
  projectUuid: ''
  tasks: ['uuid1', 'uuid2',...]
}
```
### <a name="13">kanban.sprint.done</a>
Close a sprint
```yaml
{
  uuid: ''
}
```

#### States

### <a name="15">kanban.state.create</a>
Create a new state in the kanban
```yaml
{
  projectUuid: ''
  level: [0-9]+
  name: 'Chiepherd'
}
```

### <a name="16">kanban.state.update</a>
Update a state name
```yaml
{
  uuid: ''
  name: 'Chiepherd'
}
```
### <a name="17">kanban.state.move</a>
Modify state priority and placement
```yaml
{
  uuid: ''
  level: [0-9]+
  name: 'name of state'
  label: 'project'
}
```
### <a name="18">kanban.state.delete</a>
Delete state
```yaml
{
  uuid: ''
}
```
### <a name="19">kanban.state.tasks</a>
Get all the task of a state
```yaml
{
  uuid: ''
  stateUuid: ''
}
```

#### task_assignments
### <a name="20">kanban.task_assignment.create.reply</a>
Answer the assign on an user to a task through his email
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```
### <a name="21">kanban.task_assignment.delete.reply</a>
Answer the delete of the user's assignement to a task
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```

#### tasks
### <a name="22">kanban.task.changes_points</a>
Change priority of a task
```yaml
{
  uuid: ''
  points: [0-9]+
}
```

### <a name="23">kanban.task.comments</a>
Comment a task
```yaml
{
  TaskUuid: ''
}
```

### <a name="24">kanban.task.create.reply</a>
Create a task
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
Move a task of the kanban
```yaml
{
  TaskUuid: ''
  stateUuid: ''
  priority: [0-9]+
}

### <a name="26">kanban.task.update.reply</a>
Answer of pdate a task of the kanban
```yaml
{
  uuid: ''
  title: ''
  description: ''
  ancestorId: ''
  type: ''
}
```
### <a name="29">kanban.task.delete.reply</a>
Answer the delete of a task of the kanban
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
### <a name="27">kanban.user.create.reply</a>
Answer the creation from chiepherd api
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
}
```

### <a name="28">kanban.user.update.reply</a>
Answer the update from chiepherd api
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
  nickname: ''
}
```
