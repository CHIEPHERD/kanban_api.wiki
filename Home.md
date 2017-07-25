
# Routing Keys

## overview

#### Comments
- [kanban.comment.create](#1)
- [kanban.comment.show](#2)
- [kanban.comment.delete](#3)
- [kanban.comment.update](#4)

#### Project_assignments
- [chiepherd.project_assignment.create.reply](#5)
- [chiepherd.project_assignment.update.reply](#6)
- [chiepherd.project_assignment.delete.reply](#7)

#### Projects
- [chiepherd.project.create.reply](#8)
- [chiepherd.project.update.reply](#9)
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
- [chiepherd.task_assignment.create.reply](#20)
- [chiepherd.task_assignment.delete.reply](#21)

#### tasks
- [kanban.task.changes_points](#22)
- [kanban.task.comments](#23)
- [chiepherd.task.create.reply](#24)
- [chiepherd.task.delete.reply](#29)
- [kanban.task.move](#25)
- [chiepherd.task.update.reply](#26)

#### users 
- [chiepherd.users.create.reply](#27)
- [chiepherd.users.update.reply](#28)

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

### <a name="5">chiepherd.project_assignment.create.reply</a>
Answer the assignement of an user on a project through the kanban
```yaml
{
  projectUuid: ''
  email: ''
}
```

### <a name="6">chiepherd.project_assignment.update.reply</a>
Answer the update of the user's assignement on a project through the kanban
```yaml
{
  uuid: ''
  projectUuid: ''
}
```

### <a name="7">chiepherd.project_assignment.delete.reply</a>
answer the deletion of the user's assignement on a project through the kanban
```yaml
{
  uuid: ''
}
```
### <a name="8">chiepherd.project.create.reply</a>
Answer the creation of a project and add a user as the Lead.
```yaml
{
  uuid: ''
  name: 'Chiepherd'
  label: 'project'
}
```
### <a name="9">chiepherd.project.update.reply</a>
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

### <a name="20">chiepherd.task_assignment.create.reply</a>
Answer the assign on an user to a task through his email
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```
### <a name="21">chiepherd.task_assignment.delete.reply</a>
Answer the delete of the user's assignement to a task
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```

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

### <a name="24">chiepherd.task.create.reply</a>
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
```

### <a name="26">chiepherd.task.update.reply</a>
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
### <a name="29">chiepherd.task.delete.reply</a>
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

### <a name="27">chiepherd.user.create.reply</a>
Answer the creation from chiepherd api
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
}
```

### <a name="28">chiepherd.user.update.reply</a>
Answer the update from chiepherd api
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
  nickname: ''
}
```
