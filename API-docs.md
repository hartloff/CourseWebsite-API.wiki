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


#### getSingleContent

Get only 1 piece of content from a piece of content. 

Request header: `GET /content/:content_id/`

Request body: none

Response body: 
```
{
 "content_id": <string>,             # Unique id for this content
 "title": <string>,
 "url": <string>,                    # If the format of this content is "link", the url for that link will be here
 "text_content": <string>,           # If the type of this content is text or html, the content will be here
 "type": <string>,                   # ex: "Assessment", "Training", "Resources", "Syllabus", "Learning Outcome", "Content Type"
 "category": <string>,               # ex: "hw1", "methods"
 "status": <string>,                 # ex: "released", "hidden"
 "format": <string>,                 # ex: "link, "html"
 "start_timestamp": <integer>,       # Unix timestamp in ms (ex: 1518526946432). By default, all content in a category should be sorted by this start time 
 "end_timestamp": <integer>,         # [optional] Unix timestamp in ms (ex: 1518526946432)
 "due_timestamp": <integer>,         # [optional] Unix timestamp in ms (ex: 1518526946432)
 "referenced_sections": [{"content_id": <string>,...]
}
```


#### updateSingleContent

Update 1 piece of content. If a content with this id does not exist it will be created

Request header: `POST /update-content`

Request body: 
```
{
 "content_id": <string>,             # Unique id for this content
 "title": <string>,
 "url": <string>,                    # If the format of this content is "link", the url for that link will be here
 "text_content": <string>,           # If the type of this content is text or html, the content will be here
 "type": <string>,                   # ex: "Assessment", "Training", "Resources", "Syllabus", "Learning Outcome", "Content Type"
 "category": <string>,               # ex: "hw1", "methods"
 "status": <string>,                 # ex: "released", "hidden"
 "format": <string>,                 # ex: "link, "html"
 "start_timestamp": <integer>,       # Unix timestamp in ms (ex: 1518526946432). By default, all content in a category should be sorted by this start time 
 "end_timestamp": <integer>,         # [optional] Unix timestamp in ms (ex: 1518526946432)
 "due_timestamp": <integer>,         # [optional] Unix timestamp in ms (ex: 1518526946432)
 "referenced_sections": [{"content_id": <string>,...]
}
```

Response body: 
```
{
 "message": <string>  # "success" or an error message
}
```

#### getCourse

Returns a list of all content titles and types for a specific course.

Request header: `GET /course/:course_id/`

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

Update a course. If a course with this course_id does not exist it is created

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

Add an instructor to the system. If a user with this instructor_id already exists that record will be updated with the values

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

#### unassignInstructor

Un-assigns an instructor from a course

Request header: `POST /unassign-instructor/`

Request body:
```
 { 
  "api_key": <string>,
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "course_id": <string>        # unique id for each course 
 }
```

#### getInstructorAssignments

Returns all the assignments for all instructors and courses

Request header: `GET /get-instructor-assignments/`

Request body: none

Response body: 
```
[
 { 
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "course_id": <string>        # unique id for each course 
 },
...
]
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

Add a single office hour

Request header: `POST /add-office-hour`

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


#### removeOfficeHour

Removes an office hour. You can send additional parameters as long as the following are included. The required parameters listed are the minimum needed to uniquely identify and office hour

Request header: `POST /remove-office-hour`

Request body:
```
 { 
  "api_key": <string>,
  "course_id": <string>,       # unique id for each course 
  "instructor_id": <string>,   # Unique id for each instructor/TA 
  "weekday": <string>,         # One of "M", "T", "W", "R", "F", "S", "U"
  "time_start": <string>      # Format is "HH:MM" ex: 14:00 for 2pm
 }
```

Response body: 
```
{
 "message": <string>  # "success" or an error message
}
```