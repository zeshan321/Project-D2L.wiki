## API Example
Initialize apihook class with username and password. 

`````java
ApiHook api = new ApiHook("username", "password");
`````

Load and login into the byod page. Does not need to be called more then once unless cookies are cleared or apihook is reinitialized.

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

## Objects

**CourseObject:**

String ID - Course ID<br />
String name - Course display name<br />


**ContentObject:**

String name - Content display name<br />
List<String> subContent - Sub content<br />