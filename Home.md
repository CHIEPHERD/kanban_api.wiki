# System
- Ip: 192.168.56.105
- Database name: cp_kanban
- Port: 3000
- Lang: NodeJS

# Vagrant instructions
```shell
- vagrant up
- vagrant ssh
- cd /vagrant
- redis-server &
- npm install
- npm start
```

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
Comment a task in the kanban.
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
  message: 'project'
}
```
### <a name="2">kanban.comment.show</a>
View the selected comment.
```yaml
{
  uuid: ''
}
```
### <a name="3">kanban.comment.delete</a>
Delete the selected comment.
```yaml
{
  uuid: ''
}
```
### <a name="1">kanban.comment.update</a>
Update a comment.
```yaml
{
  uuid: ''
  message: 'some message'
}
```

### <a name="5">chiepherd.project_assignment.create.reply</a>
Assign a user to a project.
```yaml
{
  projectUuid: ''
  email: ''
}
```

### <a name="6">chiepherd.project_assignment.update.reply</a>
Update a project assignment.
```yaml
{
  uuid: ''
  projectUuid: ''
}
```

### <a name="7">chiepherd.project_assignment.delete.reply</a>
Delete a project assignment.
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
Update a project through the kanban.
```yaml
{
  uuid: ''
  name: 'Chiepherd'
}
```

### <a name="10">kanban.project.states</a>
Get states of the kanban's project.
```yaml
{
  projectUuid: ''
}
```
### <a name="11">kanban.project.sprint</a>
Get the sprints of the project.
```
{
  projectUuid: ''
}
```

### <a name="12">kanban.sprint.create</a>
Create a new sprint with all these tasks.
```yaml
{
  projectUuid: ''
  tasks: 
    - 'uuid1'
    - 'uuid2'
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
Create a new state in the kanban. The level must be higher than 4, but lower or equal than the level of the higher task.
```yaml
{
  projectUuid: ''
  level: 6
  name: 'Chiepherd'
}
```

### <a name="16">kanban.state.update</a>
Update a state name
```yaml
{
  uuid: ''
  name: 'Review'
}
```
### <a name="17">kanban.state.move</a>
Modify state order. The level must be higher than 4, but lower or equal than the level of the higher task.
```yaml
{
  uuid: ''
  level: 6
}
```
### <a name="18">kanban.state.delete</a>
Delete state. It will decrement the level of the higher states. 
```yaml
{
  uuid: ''
}
```
### <a name="19">kanban.state.tasks</a>
Get all the task of a state.
```yaml
{
  stateUuid: ''
}
```

### <a name="20">chiepherd.task_assignment.create.reply</a>
Answer the assign on an user to a task through his email.
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```
### <a name="21">chiepherd.task_assignment.delete.reply</a>
Answer the delete of the user's assignement to a task.
```yaml
{
  taskUuid: ''
  email: 'some@email.fr'
}
```

### <a name="22">kanban.task.changes_points</a>
Change the points earned by accomplishing a specific task.
```yaml
{
  uuid: ''
  points: 2
}
```

### <a name="23">kanban.task.comments</a>
List all the comments of a task.
```yaml
{
  uuid: ''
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
Move a task through the states of the kanban. It can be move to an other state, and it can change order of a column.
```yaml
{
  TaskUuid: ''
  stateUuid: ''
  priority: [0-9]+
}
```

### <a name="26">chiepherd.task.update.reply</a>
Update a task.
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
Delete a task.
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
Create a task.
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
}
```

### <a name="28">chiepherd.user.update.reply</a>
Update a user.
```yaml
{
  email: 'some@email.fr'
  firstname: ''
  lastname: ''
  nickname: ''
}
```
