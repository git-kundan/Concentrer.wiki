Welcome to the Concentrer wiki!
# Requirements
* Basic pomodoro functions - start/pause/stop a pomodoro and breaks
* Adjustable small and big break times, pomodoro times - global setting, project, task and pomodoro wise setting
* create, edit, delete projects, tasks and assign pomodoro goals
* Sounds and alarms - ticks and completion
* Progress report - project, tasks, pomodoros completed, pending
# Technical Design
* Domain model
** Pomodoro Global Settings { pomodoro_time, small_break_time, long_break_time, pomodoros_in_a_set }
** Project { project_uuid, name (unique), pomodoro_goals (computed), pomodoro_time, small_break_time, long_break_time, pomodoros_in_a_set }
** Tasks { task_uuid, project_uuid (can be blank, unallocated tasks), name (non - unique), pomodoro_goal (user entered, less than actual), pomodoro_time, small_break_time, long_break_time, pomodoros_in_a_set}
** Set { pomodoro_set_uuid, task_uuid (can be blank),pomodoro_time, small_break_time, long_break_time, pomodoros_in_a_set }
** Pomodoro { pomodoro_uuid,  pomodoro_set_uuid (not blank), pomodoro_number_in_set (must be less than pomodoros_in_a_set), pomodoro_time, time_spent, break_time }
** Break { break_uuid,  break_type, last_pomodoro_uuid, break_time, time_spent (must be less than break_time), status }
** Counter { pomodoro_uuid,  pomodoro_set_uuid (not blank), pomodoro_number_in_set (must be less than pomodoros_in_a_set) }
* Architecture
* High Level Design
# Questions