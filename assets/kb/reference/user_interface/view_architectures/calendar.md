<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Calendar View

## Calendar

Calendar views display records as events in a daily, weekly, monthly or yearly
calendar.

> **Note:** By default the calendar view will be centered around the current date (today). You can pass a specific initial date to the context of the action in order to set the initial focus of the calendar on the period (see `mode`) around this date (the context key to use being `initial_date`)

Their root element is `<calendar>`. Available attributes on the root node are:

**`date_start`**

   :noindex:

   Name of the record's field holding the start date for the event.

   :requirement: Mandatory
   :type: str

**`date_stop`**

   :noindex:

   Name of the record's field holding the end date for the event.

   :requirement: Optional
   :type: str

**`date_delay`**

   :noindex:

   Alternative to `date_stop`. Provides the duration of the event instead of
   its end date (unit: hour).

   :requirement: Optional
   :type: str

**`scales`**

   :noindex:

   Comma-separated list of available scales, among `day`, `week`, `month`,
   `year`. By default, all scales are available.

   :requirement: Optional
   :type: str
   :default: `"day,week,month,year"`

**`mode`**

   :noindex:

   Default scale of the calendar.

   :requirement: Optional
   :type: `"day"`, `"week"`, `"month"` or `"year"`
   :default: `"week"`

**`color`**

   :noindex:

   Name of the record's field to use for *color segmentation*. Records in the
   same color segment are allocated the same highlight color in the calendar.

   :requirement: Optional
   :type: str

**`all_day`**

   :noindex:

   Name of the record's boolean field indicating whether the corresponding
   event is flagged as day-long, in which case duration is irrelevant.

   :requirement: Optional
   :type: str

**`aggregate`**

   :noindex:

   Name of the record's field to use to display aggregated values next to
   filters, in the filter side panel. The aggregator can be explicitly given
   (e.g. `aggregate="expected_revenue:sum"`). If not given, the aggregator of
   the field is used. Supported aggregators are `sum`, `avg`, `min`, `max`,
   `count` and `count_distinct`.

   :requirement: Optional
   :type: str

**`event_limit`**

   :noindex:

   Limits the number of events displayed in calendar cells, in `month` scale, and
   for all-day events in `week` and `day` scales. If there are more events than
   the limit, a "more" button is added to show the rest of the events in a popover.

   :requirement: Optional
   :type: int
   :default: 5

**`show_unusual_days`**

   :noindex:

   If set to true weekend days and public holidays have a greyed out background.

   :requirement: Optional
   :type: bool
   :default: `False`

**`hide_date`**

   :noindex:

   Set it to true to hide the date part in the record's popover.

   :requirement: Optional
   :type: bool
   :default: `False`

**`hide_time`**

   :noindex:

   Set it to true to hide the time part in the record's popover.

   :requirement: Optional
   :type: bool
   :default: False

**`month_overflow`**

   :noindex:

   By default, in month mode, the last days of the previous month and the first
   days of the next months are displayed, as well as their events. This option
   allows to disable this such that those sibling days are greyed out and their
   events aren't displayed.

   :requirement: Optional
   :type: bool
   :default: `True`

**`show_date_picker`**

   :noindex:

   By default, a mini calendar (in month mode) is displayed in the side panel,
   next to the main calendar. This option allows to remove it by setting it to
   `False`.

   :requirement: Optional
   :type: bool
   :default: `True`

**`event_open_popup`**

   :noindex:

   If true, open events in dialog to edit them, otherwise, open them in a
   classical form view.

   :requirement: Optional
   :type: bool
   :default: `False`

**`form_view_id`**

   :noindex:

   View to open when the user creates or edits an event. By default, uses the
   form view of the current action, if any.

   :requirement: Optional
   :type: int

**`quick_create`**

   :noindex:

   Enables quick event creation on click: only asks the user for a `name` and
   tries to create a new event with just that and the clicked event time. Falls
   back to a full form view if the quick creation fails.

   :requirement: Optional
   :type: bool
   :default: `True`

**`create_name_field`**

   :noindex:

   Name of the record's field holding the display name of the record. This field
   is used when creating records through the 'quick create' mechanism.

   :requirement: Optional
   :type: str
   :default: `name`

**`quick_create_view_id`**

   :noindex:

   Id of the form view to open when the attribute `quick_create` is set and the
   user creates an event, instead of the default dialog which only allows to
   specify a name.

   :requirement: Optional
   :type: int

**`multi_create_view`**

   :noindex:

   Reference of a form view. When set, in **month** scale, allows to create (and
   delete) records in batches by clicking on calendar cells or by selecting an
   area of calendar cells. One record is then created for each selected cell and
   for each active filter's value, with the values of the multi create form view,
   which is displayed in the side panel. In delete mode, all records displayed
   in selected cells are deleted.

   Note: if the side panel contains multiple filter sections, only the first one
   is used, to avoid a combinatorial explosion.

   :requirement: Optional
   :type: str

**`create`**

   :noindex:

   Disable/enable record creation on the view.

   :requirement: Optional
   :type: bool
   :default: `True`


**`edit`**

   :noindex:

   Disable/enable record edition on the view.

   :requirement: Optional
   :type: bool
   :default: `True`


**`delete`**

   :noindex:

   Disable/enable record deletion on the view.

   :requirement: Optional
   :type: bool
   :default: `True`

**`string`**

   :noindex:

   The view title. It is displayed only if you open an action that has no name and whose target is
   `new` (opening a dialog).

   :requirement: Optional
   :type: str
   :default: `''`


## Components


Calendar views accept a single type of child elements: `<field>`. Those fields
are displayed in a popover, in the given order, which opens when a record
(a calendar event) is clicked.

> **Note:** Fields in the popover are readonly. If the `edit` action is available, an `Edit` button is displayed in the popover, to open a form view where fields can be edited.

Field nodes can have the following attributes:

**`name`**

   :noindex:

   The name of the field to render.

   :requirement: Mandatory
   :type: str

**`widget`**

   :noindex:

   The widget used to represent the field. The selected widget can change the way the field is
   rendered and/or the way it can be edited. It refers to a Javascript implementation (an Owl
   component) registered to the `fields` registry.

   :requirement: Optional
   :type: str


**`invisible`**

   :noindex:

   Python expression indicating whether the field should be displayed or not.
   Other fields of the model can be used in the expression, as long as those
   fields are also declared here.

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`

**`options`**

   :noindex:

   Python expression encoding an object of options for the field. In particular,
   the option `icon`, allowing to specify, as classnames, which icon to display
   in front of the field in the popover (for instance, `fa fa-users`). If no
   icon is given, the option `string` can be set, and its value is then used as
   label, displayed in front of the field.

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `{}`

Specifying a `<field>` in a calendar arch also allows to customize the filter
side panel, by setting the `filters` attribute. Extra attributes are then
available for that matter:

**`filters`**

   :noindex:

   If set to true, the field can be used as filter, from the side panel of the
   calendar.

   :requirement: Optional
   :type: bool
   :default: `False`

**`avatar_field`**

   :noindex:

   Only for relational fields. Specify the name of the field on the co-model to
   use to display as avatar in front of field values in the side panel filters.

   :requirement: Optional
   :type: str

**`color`**

   :noindex:

   Specify which field to use to colorize the checkbox in the side panel filters.
   By default, the color attribute of the calendar view is used to match events
   with values in the filters.

   :requirement: Optional
   :type: str

**`write_model`**

   :noindex:

   Allows to create new filter values on the fly. The given model is then used
   as model for those filters.  To combine with `write_field`.

   :requirement: Optional
   :type: str

**`write_field`**

   :noindex:

   Combined with `write_model`, specifies the field name, in the given model,
   to use to encode the filter value.

   :requirement: Optional
   :type: str

**`filter_field`**

   :noindex:

   Combined with `write_model`, specifies the field name, in the given model,
   to use to encode the status of the filter (whether it is checked or not).

   :requirement: Optional
   :type: str