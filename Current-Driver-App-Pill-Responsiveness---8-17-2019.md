### Source File
Widget service file for Pill: `/driver-app/android/app/src/main/java/com/ridealto/driver/WidgetService.java`

Widget Layout file: `/driver-app/android/app/src/main/res/layout/widget.xml`

### Behavior
On receiving vehicle status info, the following two pieces of data will be extracted:

`Boolean doNotDisturbStatus` from `data.getVehicleStatusInfo.currentTrip.passenger.doNotDisturbStatus`

`Boolean isNotificationPending` from `data.getVehicleStatusInfo.currentTrip.driver.pendingNotification`

**IF** isNotificationPending is **TRUE**, eg. an upcoming trip is canceled, a stacked trip, an upcoming trip

set the pill image resource to `widget_button_alert`, i.e. give a visual indication