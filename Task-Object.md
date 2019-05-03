## Task Properties/Members
#### Name
This is a string that contains the name that the user will 
see when a task is displayed.
#### ID
The id is an internal property that is used to deal with duplicate task.
#### Importance
This is a number that is used to rank the importance of the task. The scale is 1 to 10.
#### Urgency
This is a number that is used to rank the urgency of the task. Urgency related to Due Date, but is independent. One the graphical interface, the location of a task on the urgency axis will change the closer to the due date the task is, but the urgency value stays the same. The scale is 1 to 10.
#### Category
Categories are a user defined grouping of tasks. The groupings have default properties to allow for quicker entry of tasks.
#### Duration
This is the estimated length of time to complete the task. This is stored as an integer number in minutes.
#### Due Date
The date that the task is due.
#### Status 
The status allows for denoting what state the task is in. NOT_YET_STARTED, WORK_IN_PROGRESS, DONE, DEFERRED, NOT_GOING_TO_HAPPEN. 
#### Recurrence
This denotes if the task recurse, and if so on what interval.
#### Amount Done
The user enters the amount of time spend on the task, allowing for estimates of how much longer it will take to complete. Additionally, it can be used to look back and see how long tasks took. This is an integer value in minutes.

***
## Task Properties/Member Functions

## Public Static Variables:

`float MIN_IMPORTANCE` - Minimum importance. Scales slider bar min/max.

`float MAX_IMPORTANCE` - Maximum importance. Scales slider bar min/max.

`float MIN_URGENCY` - Minimum urgency. Scales slider bar min/max.

`float MAX_URGENCY` - Maximum urgency. Scales slider bar min/max.

## Public Member Attributes:

`std::string name` - Name of the task given by the user. Defaults to "New Task"

`float importance` - Importance of the task. Between [Task::MIN_IMPORTANCE, Task::MAX_IMPORTANCE]. Defaults to 0.

`float urgency` - Urgency of the task. Between [Task::MIN_URGENCY, Task::MAX_URGENCY]. Defaults to 0.

`std::shared_ptr<Category> ptrToCategory` - DEPRECATED.

## Public Member Functions

#### std::string getDuration();

#### void setDuration(int duration, std::string unit);

#### status getStatus();

#### void setStatus(status new_status);

#### bool isRecurring();
Returns true if the task is recurring.

#### std::string getRecurrence();

#### void setRecurrence(std::string recurrence);

#### float getAmountCompleted();

#### void setAmountCompleted(float);

#### int getId();