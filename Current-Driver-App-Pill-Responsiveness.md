**August 17 2019**
### Source File
Widget service file for Pill: `/driver-app/android/app/src/main/java/com/ridealto/driver/WidgetService.java`

Widget Layout file: `/driver-app/android/app/src/main/res/layout/widget.xml`

### Behavior
On receiving vehicle status info, the following two pieces of data will be extracted:

`Boolean doNotDisturbStatus` from `data.getVehicleStatusInfo.currentTrip.passenger.doNotDisturbStatus`

`Boolean isNotificationPending` from `data.getVehicleStatusInfo.currentTrip.driver.pendingNotification`

**IF** isNotificationPending is **TRUE**, eg. an upcoming trip is canceled, a stacked trip, an upcoming trip

set the pill image resource to `widget_button_alert`, i.e. a visual indication of pill color changing from `copper` to `red`

check the value of `_notificationPendingCycleCount`, if it equals to `0`, play the notification sound.

Increment `_notificationPendingCycleCount` in value by 1.

if `_notificationPendingCycleCount` equals to `6`, reset `_notificationPendingCycleCount` to `0`

**IF** isNotificationPending is **FALSE**

set the pill image resource to `widget_button_dark` if DND is on, `widget_button`(the default copper) if off

