### Introduction
API for accessing course data

#### getCourseList

Returns a list of all available courses.

Request header: `GET /course-list/`

Request body: none

Response body: 
```
[
 { 
  "course_id": <string>,        # unique id for each course 
  "course_number": <string>,    # "cse250"
  "semester": <string>,         # "s18" 'u' for summer courses
  "title": <string>             # "Data Structures"
 },
...
]
```


#### getCourse

Returns a list of all content titles and types for a specific course.

Request header: `GET /course/:course_id/`

[alt] [!not yet implemented] Request header: `GET /course/:course_id/section/:section_id` returns content where section_id is blank (course-level content) or is equal to :section_id

[alt] [!not yet implemented] Request header: `GET /course/:course_id/section-name/:section_name_id` returns content where section_name_id is blank (course/section-level content) or is equal to section_name_id

Request body: none

Response body: 
```
{ 
 "course_id": <string>,        # unique id for each course 
 "course_number": <string>,    # "cse250"
 "semester": <string>,         # "s18" 'u' for summer courses
 "title": <string>,            # "Data Structures"
 "all_content":
 [
  {
   "type": <string>,                # ex. "assignments", "lectures", "labs", "slides", "syllabus"
   "content": 
    [
     {
      "type": <string>,            # can be different than the type one level up (though it probably shouldn't be in the future)
      "content_id": <string>,      # unique within the course. ex. "hw2", "arrays_lecture", "security_activity"
      "title": <string>,           # ex. "Homework 2: Arrays in Practice"
      "due_date": <string>,        # [optional] if this doesn't exists then no due date should be displayed
      "section_id": <string>,      # [optional] present if the content only applies to a particular section
      "section_group_id": <string> # [optional] present if the content only applies to a particular subsection
     },
     ...
    ]
  },
  ...
 ],
 "modules": 
 [
  {},...
  # Custom modules that can be added to the course. Might be future tech. Previously implemented with flags as seen below
  # "use_student_account": true,
  # "student_options": false,
  # "has_project": false,
  # "use_autolab": true,
  # "questions_enabled": true,
  # "message": ""
 ]
}
```


#### getContent

Get a specific piece of content for a course. 

Request header: `GET /course/:course_id/:content_id`

Request body: none

Response body: 
```
{
 "type": <string>,              # ex. "assignments", "lectures", "labs", "slides", "syllabus"
 "content_id": <string>,        # unique within the course. ex. "hw2", "arrays_lecture"
 "title": <string>,             # ex. "Homework 2: Arrays in Practice"
 "due_date": <string>,          # [optional] if this doesn't exists then no due date should be displayed
 "section_id": <string>,        # [optional] present if the content only applies to a particular section
 "section_group_id": <string>   # [optional] present if the content only applies to a particular subsection
 "sections": 
 [
  {
   "section_id": <string>,
   "section_title": <string>,          
   "section_content": <string>,  # The HTML to be displayed for this section
   "referenced_sections": [{"course_id": <string>, "content_id": <string>, "section_id": <string>}]
  },
  ...
 ]
}
```



#### getSingleSection

Get only 1 section from a piece of content. 

Request header: `GET /course/:course_id/:content_id/:section_id`

Request body: none

Response body: 
```
{
 "section_id": <string>,
 "section_title": <string>,          
 "section_content": <string>,  # The HTML to be displayed for this section
 "referenced_sections": [{"course_id": <string>, "content_id": <string>, "section_id": <string>}]
}
```


#### getCourseObject

Returns an object containing all the information for a given course

Request header: `GET /course/object/:course_id`

Request body: none

Response body: 
```
{
 "course_id": <string>,      
 "course_number": <string>,  
 "semester": <string>,        
 "title": <string>, 
 "all_content": 
 [
  {
  "type": <string>,              # ex. "assignments", "lectures", "labs", "slides", "syllabus"
  "content": 
   [
    {
     "type": <string>,              # ex. "assignments", "lectures", "labs", "slides", "syllabus"
     "content_id": <string>,        # unique within the course. ex. "hw2", "arrays_lecture"
     "title": <string>,     # ex. "Homework 2: Arrays in Practice"
     "due_date": <string>,          # [optional] if this doesn't exists then no due date should be displayed
     "section_id": <string>,        # [optional] present if the content only applies to a particular section
     "section_group_id": <string>   # [optional] present if the content only applies to a particular subsection
     "sections": 
     [
      {
       "section_id": <string>,
       "section_title": <string>,          
       "section_content": <string>,  # The HTML to be displayed for this section
       "referenced_sections": [{"course_id": <string>, "content_id": <string>, "section_id": <string>}]
      },
      ...
     ]
    },
    ...
   ],
   ...
  },
  ...
 ],
 "modules": 
 [
  {},...
 ]
}
```


#### addOrUpdateCourse

Update a course. If a course with this course_id does not exists, create it.

Warning: The entire course object must be sent. Any missing content will be removed.

Request header: `POST /course/update`

Request body: 
```
{
 "api_key": <string>,
 "course_object": <CourseObject>
}
```

Response body: 
```
{
 "message": <string>  # "success" or an error message
}
```


#### getInstructors

Returns all instructors for a specific course.

Request header: `GET /instructors/:course_id/`

Request body: none

Response body: 
```
[
 { 
  "instructor_id": <string>,    # Unique id for each instructor/TA 
  "type": <string>,             # Ex: "Instructor", "TA"
  "name": <string>,             # Full name of instructor
  "email": <string>
 },
...
]
```

#### addInstructor

Add an instructor to the system

Request header: `POST /add-instructor/`

Request body:
```
 { 
  "api_key": <string>,
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "type": <string>,            # Ex: "Instructor", "TA"
  "name": <string>,            # Full name of instructor
  "email": <string>
 }
```

Response body: 
```
{
 "message": <string>  # "success" or an error message
}
```

#### assignInstructor

Assigns an instructor to a course

Request header: `POST /assign-instructor/`

Request body:
```
 { 
  "api_key": <string>,
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "course_id": <string>        # unique id for each course 
 }
```

#### getOfficeHours

Returns all office hours for a specific course.

Request header: `GET /office-hours/:course_id/`

Request body: none

Response body: 
```
[
 { 
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "weekday": <string>,         # One of "M", "T", "W", "R", "F", "S", "U"
  "location": <string>,        # Ex: "Davis 201"
  "time_start": <string>,      # Format is "HH:MM" ex: 14:00 for 2pm
  "time_end": <string>         # Format is "HH:MM" ex: 15:00 for 3pm
 },
...
]
```

#### addOfficeHour

Returns all office hours for a specific course.

Request header: `POST /office-hours/:course_id/`

Request body:
```
 { 
  "api_key": <string>,
  "course_id": <string>,       # unique id for each course 
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "weekday": <string>,         # One of "M", "T", "W", "R", "F", "S", "U"
  "location": <string>,        # Ex: "Davis 201"
  "time_start": <string>,      # Format is "HH:MM" ex: 14:00 for 2pm
  "time_end": <string>         # Format is "HH:MM" ex: 15:00 for 3pm
 }
```

Response body: 
```
{
 "message": <string>  # "success" or an error message
}
```