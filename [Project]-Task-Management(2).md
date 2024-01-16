

```
# accounts / models.py
from django.contrib.auth.models import AbstractUser
from django.db import models
from task.models import Team

class User(AbstractUser):
    """
    User Model
    Define relations between User and Team
    """
    username = models.CharField(max_length=30, unique=True, verbose_name="아이디")
    team = models.ForeignKey(
        Team, on_delete=models.SET_NULL, null=True, blank=True, verbose_name="팀명"
    )

    REQUIRED_FIELDS = []

    def __str__(self):
        return self.username
```

- AbstractUser is an abstract base class in Django used to extend the default user model. The User model extends Django's default AbstractUser model and defines the relationship between users and teams.
    ```
    - User class: This class extends the AbstractUser model and defines the username and team fields.

    - team field: This field is a ForeignKey that represents the relationship between a user and a team. It establishes a relationship with the Team model and is configured with the on_delete=models.SET_NULL option, meaning that if a user is not part of a team, it will be set to null.

     - REQUIRED_FIELDS: This variable defines a list of fields that are required when creating a user. In this case, it's empty, so only the default fields (username, password, email) are required. You can use this variable to specify additional fields required for user creation and management.

     - str method: This method is used to represent a user object as a string. Here, it is configured to return the user's username.
    ```
- The on_delete option is one of the options used when defining relationship fields like ForeignKey, OneToOneField, and ManyToManyField in Django models. This option specifies how the system should behave when the related object (associated model) is deleted.

- The on_delete option can have one of the following values:

      - models.CASCADE: If the related object is deleted, all associated objects are also deleted. For example, if there is a relationship between users and posts, when a user is deleted, all their associated posts will be deleted as well.

      - models.PROTECT: Prevents the deletion of the related object, protecting it from being deleted. For example, if users are related to profiles, using PROTECT prevents the deletion of a user if there is a related profile.

      - models.SET_NULL: If the related object is deleted, the field in the related object's model is set to null. This option requires that the field allows null values. For instance, if users are related to profiles, when a user is deleted, the user field in the profile can be set to null.

      - models.SET_DEFAULT: If the related object is deleted, the field in the related object's model is set to its default value. This option requires that the field has a default value defined.

       - models.SET(): If the related object is deleted, the field in the related object's model is set to a specified value. You can define the value to be set using a custom function or model method.

        - models.DO_NOTHING: Does not perform any action. When the related object is deleted, no action is taken. This option should be used with caution, as it requires direct management of data integrity.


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
    # Check if the subtask is marked as complete and has no completion date set
    if self.is_complete and not self.completed_date:
        self.completed_date = datetime.datetime.now()
    # Check if the subtask is marked as incomplete but has a completion date set
    elif not self.is_complete and self.completed_date:
        self.completed_date = None

    # Save the subtask object
    super(SubTask, self).save(*args, **kwargs)

    # Check if all subtasks related to the same task are complete
    if self.task.subtasks_task.filter(is_complete=False).count() == 0:
        # If all subtasks are complete, mark the parent task as complete
        self.task.is_complete = True
        self.task.completed_date = datetime.datetime.now()  # Update the completion date
        self.task.save()
    else:
        # If not all subtasks are complete, mark the parent task as incomplete
        self.task.is_complete = False
        self.task.completed_date = None
        self.task.save()


```

- Team Model:

       - name field: A field that stores the team name.
       - __str__ method: A method that represents a team object as a string.
       - create_default_teams Function:
       - A function that acts as a post-migrate signal receiver and creates initial team data when the app's name is 'task.'

- Task Model:

        - create_user field: Defines the relationship with the user who created the task.
        - team field: Defines the relationship with the team to which the task belongs.
        - title field: A field that stores the task title.
        - content field: A field that stores the task content.
        - is_complete field: A field that indicates whether the task is complete.
        - completed_date field: A field that stores the completion date of the task, optional.
        - created_at field: A field that stores the creation date of the task, automatically generated.
        - modified_at field: A field that stores the modification date of the task, automatically generated.
        - __str__ method: A method that represents a task object as a string.
        - save method: A method called when saving a task object, performs additional actions.

- SubTask Model:

        `- team field: Defines the relationship with the team to which the subtask belongs.`
        `- task field: Defines the relationship with the parent Task.`
        `- title field: A field that stores the subtask title.`
        `- is_complete field: A field that indicates whether the subtask is complete.`
        `- completed_date field: A field that stores the completion date of the subtask, optional.`
        `- created_at field: A field that stores the creation date of the subtask, automatically generated.`
        `- modified_at field: A field that stores the modification date of the subtask, automatically generated.`
        `- __str__ method: A method that represents a subtask object as a string.`
        `- save method: A method called when saving a subtask object, performs additional actions.`