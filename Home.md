This Wiki will help document the A3H PonoRez WordPress plugin. The plugin provides an administrative interface and a collection of shortcodes for interfacing with the PonoRez system.

# Activity Shortcodes

Activities are single activity units. PonoRez treats each specific activity at each specific time individually. This means that an activity that is not grouped together (for instance, a tour with just one time each day) can use the activity shortcodes below.

Many of these shortcodes also work with activity *groups*, which are covered in the next section.

## pr_activity
## pr_activity_name
## pr_activity_description
## pr_datepicker
## pr_guest_type_list
## pr_guest_type
## pr_hotel_select
## pr_hotel_room
## pr_transportation
## pr_check_availability
## pr_load_activity
## pr_guest

# Activity Group Shortcodes

PonoRez can be used to create groups of activities. For instance, if a tour runs at 11am, 1pm, and 3pm, each time is an individual activity in the PonoRez system. They can be grouped together using the WordPress plugin administration panel and then used with these shortcodes.

The plugin tries to automate as much of the activity grouping as it can. This saves a lot of work for the website builder. It works best when the activity data in the PonoRez system is **consistent** and **accurate**.

To see an example of an activity group page with shortcodes, check [[Activity Group Example|ActivityGroupExample]]. 

## pr_group
## pr_group_times
## pr_total_price
## pr_policy_checkbox
## pr_book_now
## pr_trans
## pr_group_hotel_select
## pr_group_transportation
