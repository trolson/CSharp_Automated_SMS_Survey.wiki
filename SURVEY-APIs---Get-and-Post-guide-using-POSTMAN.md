## The SMS Automate Survey Application APIs:

**POST:**

* To do a post request to create a new survey, open postman and change the type to POST. In the URL request field, enter:

<ngrok_url>/api/surveys

Navigate to the Body tab below the request url and enter: 

`{
    "surveyName": "survey_name",
    "phoneNumber": "survey_phone_number"
}`

![](http://i.imgur.com/Fqn4uOi.png)

* Additionally, you can do a post to create a new survey and add questions to that survey in the same post. To do this, in the url request field enter: 

<ngrok_url>/api/surveys

Navigate to the Body tab below the request url and enter: 

`{
    "surveyName": "survey_name",
    "phoneNumber": "survey_phone_number",
    "questions": [
        {
            "questionText": "question_text_1",
            "questionIndex": 0
        },
        {
            "questionText": "question_text_2",
            "questionIndex": 1
        },
        {
            "questionText": "question_text_3",
            "questionIndex": 2
        },
        {
            "questionText": "question_text_4",
            "questionIndex": 3
        }
    ]
}`

![](http://i.imgur.com/DbVlIyO.png)