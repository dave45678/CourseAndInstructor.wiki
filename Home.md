## How to populate an HTML Drop Down list from the controller

#### Example: https://github.com/mhussainshah1/CloudinaryTransformation

In this example You will be adding a new course. Each course will need an instructor.
In the home controller, add the list of instructors to the model as an attribute. This is used
to display the instructor name and id in the html select (drop down list).
Then use a thymeleaf for loop to populate the instructors. Spring Boot will populate the instructor 
field 

```java
@RequestMapping("/")
public String listCourses(Model model) {
	model.addAttribute("courses", courseRepository.findAll());
	return "list";
}
	
@GetMapping("/add")
public String courseForm(Model model) {
	model.addAttribute("instructors", instructorRepository.findAll());
	model.addAttribute("course", new Course());
	return "courseform";
}

   @PostMapping("/process")
    public String processForm(@Valid Course course, BindingResult result, Model model) {
        if (result.hasErrors()) {
            model.addAttribute("instructors", instructorRepository.findAll());
            return "courseform";
        }
        courseRepository.save(course);
        return "redirect:/";
    }	
```



```html	
<!DOCTYPE html>
<html lang="en" xmlns:th="www.thymeleaf.org">
<head>
    <meta charset="UTF-8" />
    <title>SpringBoot Lesson 10</title>
</head>
<body>
    <div th:replace="base :: nav"></div>
    <form action="#"
          th:action="@{/process}"
          th:object="${course}"
          method="POST">
        <input type="hidden" th:field="*{id}" />
        Title: <input type="text" th:field="*{title}" />
        <span th:if="${#fields.hasErrors('title')}" th:errors="*{title}"></span> <br/>

        Instructor:
        <select name="instructor" id="instructor" class="custom-select" th:field="*{instructor}">
            <option value="">Select Instructor</option>
            <option th:each="instruct : ${instructors}"
                    th:value="${instruct.id}"
                    th:text="${instruct.name}"/>
        </select><br/>

        Description: <textarea rows="3" th:field="*{description}" />
        <span th:if="${#fields.hasErrors('description')}" th:errors="*{description}"></span> <br/>
        Credit: <input type="text" th:field="*{credit}" />
        <span th:if="${#fields.hasErrors('credit')}" th:errors="*{credit}"></span> <br/>
        <br/>
        <input type="submit" value="Submit" />
    </form>
</body>
</html>
```

