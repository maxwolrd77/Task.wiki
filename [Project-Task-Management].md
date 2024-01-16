```
import datetime
from django.db import models
from django.conf import settings 
from django.db.models.signals import post_migrate
from django.dispatch import receiver

class Team(models.Model):
    """
    Team Model
    Model for storing team information.

    Attributes:
        name (CharField): Field to store the team name, unique.

    Methods:
        __str__: Represents a team object as a string.
    """
    name = models.CharField(
        max_length=100, unique=True
    )

    def __str__(self):
        return self.name

# Using post_migrate signal receiver to create initial Team data
@receiver(post_migrate)
def create_default_teams(sender, **kwargs):
    if sender.name == 'task':  # Only create initial data if the app name is 'task'
        default_teams = ["Danbi", "Darae", "Blablabla", "Cheollo", "Dangi", "Haetae", "Supi"]
        for team_name in default_teams:
            Team.objects.get_or_create(name=team_name)

class Task(models.Model):
    """
    Task Model
    Model for storing user's task information.

    Attributes:
        create_user (ForeignKey): Defines the relationship with the user who created the task.
        team (ForeignKey): Defines the relationship with the team to which the task belongs.
        title (CharField): Field to store the task title.
        content (TextField): Field to store the task content.
        is_complete (BooleanField): Field to indicate whether the task is complete.
        completed_date (DateTimeField): Field to store the completion date of the task, optional.
        created_at (DateTimeField): Field to store the creation date of the task, automatically generated.
        modified_at (DateTimeField): Field to store the modification date of the task, automatically generated.

    Methods:
        __str__: Represents a task object as a string.
        save: Method called when saving a task object, performs additional actions.
    """
    create_user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    team = models.ForeignKey(Team, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_complete = models.BooleanField(default=False)
    completed_date = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.title  # Return the title of the task as a string.

    def save(self, *args, **kwargs):
        if self.is_complete and not self.completed_date:
            self.completed_date = datetime.datetime.now()
        elif not self.is_complete and self.completed_date:
            self.completed_date = None

        # Check if the Task object is already saved in the database
        if self.id is None:
            # If the Task object is not saved, create a SubTask
            super(Task, self).save(*args, **kwargs)  # Save the Task
            SubTask.objects.create(task=self, team=self.team, title="Main Team")
        else:
            # If the Task object is already saved, only save the Task
            super(Task, self).save(*args, **kwargs)

# SubTask Model Definition
class SubTask(models.Model):
    """
    SubTask Model
    Model for storing subtask information related to a Task.

    Attributes:
        team (ForeignKey): Defines the relationship with the team to which the subtask belongs.
        task (ForeignKey): Defines the relationship with the parent Task.
        title (CharField): Field to store the subtask title.
        is_complete (BooleanField): Field to indicate whether the subtask is complete.
        completed_date (DateTimeField): Field to store the completion date of the subtask, optional.
        created_at (DateTimeField): Field to store the creation date of the subtask, automatically generated.
        modified_at (DateTimeField): Field to store the modification date of the subtask, automatically generated.

    Methods:
        __str__: Represents a subtask object as a string.
        save: Method called when saving a subtask object, performs additional actions.
    """
    team = models.ForeignKey(
        Team, on_delete=models.CASCADE, related_name="subtasks_team"
    )
    task = models.ForeignKey(
        Task, on_delete=models.CASCADE, related_name="subtasks_task"
    )
    title = models.CharField(max_length=200)
    is_complete = models.BooleanField(default=False)
    completed_date = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.task.title 

    def save(self, *args, **kwargs):
        if self.is_complete and not self.completed_date:
            self.completed_date = datetime.datetime.now()

        elif not self.is_complete and self.completed_date:
            self.completed_date = None

        super(SubTask, self).save(*args, **kwargs)

        if self.task.subtasks_task.filter(is_complete=False).count() == 0:
            self.task.is_complete = True
            self.task.completed_date = datetime.datetime.now()  # Modified part
            self.task.save()
        else:
            self.task.is_complete = False
            self.task.completed_date = None
            self.task.save()

```

- Team Model:

name field: A field that stores the team name.
__str__ method: A method that represents a team object as a string.
create_default_teams Function:

A function that acts as a post-migrate signal receiver and creates initial team data when the app's name is 'task.'

- Task Model:

create_user field: Defines the relationship with the user who created the task.
team field: Defines the relationship with the team to which the task belongs.
title field: A field that stores the task title.
content field: A field that stores the task content.
is_complete field: A field that indicates whether the task is complete.
completed_date field: A field that stores the completion date of the task, optional.
created_at field: A field that stores the creation date of the task, automatically generated.
modified_at field: A field that stores the modification date of the task, automatically generated.
__str__ method: A method that represents a task object as a string.
save method: A method called when saving a task object, performs additional actions.
SubTask Model:

team field: Defines the relationship with the team to which the subtask belongs.
task field: Defines the relationship with the parent Task.
title field: A field that stores the subtask title.
is_complete field: A field that indicates whether the subtask is complete.
completed_date field: A field that stores the completion date of the subtask, optional.
created_at field: A field that stores the creation date of the subtask, automatically generated.
modified_at field: A field that stores the modification date of the subtask, automatically generated.
__str__ method: A method that represents a subtask object as a string.
save method: A method called when saving a subtask object, performs additional actions.




