## Send a manual POST request
To make a manual POST request to the slack app, you can use Postman or something similar and put for the URL: `localhost:8000/moderations/moderations/` and for the body one of the following (depending on which action on the Careervillage webpage you want to simulate):

### Make a question:
```
{"content": "New content! Student <https://careervillage.org/users/25/student/|student 4.> posted the <https://careervillage.org/questions/111/title-of-a-question2|question>:\n>_*This is the title of a question*_\n>This is the body of a question #test #testing\n>\n*End of post*", "content_key": 111, "content_author_id": "student4@gmail.com", "action": "moderate", "action_author_id": "student4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Make an answer:
```
{"content": "New content! Professional <https://careervillage.org/users/16/professional/|professional 4.> posted the <https://careervillage.org/questions/111/title-of-a-question2/115|answer> in response to <https://careervillage.org/questions/111/title-of-a-question2|Title of a question2>:\n>Content of the answer\n*End of post*", "content_key": 115, "content_author_id": "professional4@gmail.com", "action": "moderate", "action_author_id": "professional4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Make a step of an answer:
```
{"content": "New content! Professional <https://careervillage.org/users/16/professional/|professional 4.> posted Next Step number 0 on answer number <https://careervillage.org/questions/111/title-of-a-question2/115|115>:\n>Content of the step\n*End of post*", "content_key": 116, "content_author_id": "professional4@gmail.com", "action": "moderate", "action_author_id": "professional4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Make a comment:
```
{"content": "New content! Student <https://careervillage.org/users/25/student/|student 4.> posted the <https://careervillage.org/questions/111/title-of-a-question2#112|comment>:\n>This is the content of a comment\n*End of post*", "content_key": 112, "content_author_id": "student4@gmail.com", "action": "moderate", "action_author_id": "student4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Change Career goal statement:
```
{"content": "New Career Goal Statement! Student <https://careervillage.org/users/25/student/|student 4.> posted the <https://careervillage.org/users/25/|careergoalsstatement> (ID=113):\n>_*Here goes the career goal statement*_\n>\n*End of post*", "content_key": 113, "content_author_id": "student4@gmail.com", "action": "moderate", "action_author_id": "student4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Create a new todo:
```
{"content": "New ToDo! Student <https://careervillage.org/users/25/student/|student 4.> posted the <https://careervillage.org/users/25/todolists/50/exploration|todo> (ID=114):\n>_*Content of the todo*_\n>\n*End of post*", "content_key": 114, "content_author_id": "student4@gmail.com", "action": "moderate", "action_author_id": "student4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Change profile picture:
```
{"content": "Professional <https://careervillage.org/users/16/professional/|professional 4.> changed the profile image <https://res.cloudinary.com/dnmaljpbv/image/upload/v1633355484/16.jpg>", "content_key": "https://res.cloudinary.com/dnmaljpbv/image/upload/v1633355484/16.jpg", "content_author_id": "professional4@gmail.com", "action": "moderate", "action_author_id": "professional4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

### Change about page:
```
{"content": "New content! Student <https://careervillage.org/users/25/student/|student 4.> posted the <https://careervillage.org/users/25/student/|about me>:\n>>>This is the content of the about page\n *End of post*", "content_key": "661b06bd64a6f270bd08f64882bcaf24", "content_author_id": "student4@gmail.com", "action": "moderate", "action_author_id": "student4@gmail.com", "auto_approve": "False", "auto_flag": "False"}
```

* In the about page request for content_key it sends the MD5 hash of the content.