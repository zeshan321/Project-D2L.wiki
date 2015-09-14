Initialize apihook class with username and password. 

`````java
ApiHook api = new ApiHook("username", "password");
`````

Load and login byod page.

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
for (ContentObject co: api.getCourseContent("6594660")) {
	System.out.println("Name: " + co.name);
	System.out.println("Size: " + co.subContent.size());
}
`````