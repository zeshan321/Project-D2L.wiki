## API Example
Initialize apihook class with username and password. 

`````java
ApiHook api = new ApiHook("username", "password");
`````

Loads the byod page. Does not need to be called more then once unless cookies are cleared or apihook is reinitialized.

`````java
api.loadPage();
`````

Get courses list.

`````java
System.out.println("Courses List:");
for (CourseObject co: api.getCourses()) {
	System.out.println("ID: " + co.ID);
	System.out.println("Name: " + co.name);
}
`````

Get course content. Requires course ID.

`````java
System.out.println("Course Content:");
for (ContentObject co: api.getCourseContent("Course ID")) {
	System.out.println("Name: " + co.name);
	System.out.println("Size: " + co.subContent.size());
}
`````

Get locker content. Requires boolean value to give display preview link if possible.

`````java
System.out.println("Locker Content:");
for (LockerObject lo: api.getLocker(false)) {
	System.out.println("Name: " + lo.name);
	System.out.println("Link: " + lo.link);
}
`````

Get notifications. Requires course ID? D2L requires a course id for notifications but still works without it. You can put a random number if needed.

`````java
System.out.println("Notifications:");
for (NotificationObject no: hook.getNotifications("Course ID")) {
	System.out.println("Title: " + object.title);
	System.out.println("Desc: " + object.desc);
	System.out.println("Date: " + object.date);
}
`````
## Objects

**CourseObject:**

String ID - Course ID<br />
String name - Course display name<br />


**ContentObject:**

String name - Content display name<br />
List<String> subContent - Sub content<br />


**LockerObject:**

String name - File name<br />
String link - File link<br />


**NotificationObject:**

String title - Notification title<br />
String desc - Notification desc<br />
String date - Notification date<br />