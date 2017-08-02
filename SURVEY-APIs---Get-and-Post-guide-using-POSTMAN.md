## The SMS Automate Survey Application APIs:

***


**POST:**

* To do a post request to create a new survey, open postman and change the type to POST. In the URL request field, enter:

<ngrok_url>/api/surveys

Navigate to the Body tab below the request url and enter: 

`{
    "surveyName": "survey_name",
    "phoneNumber": "survey_phone_number"
}`

![](http://i.imgur.com/Fqn4uOi.png)
***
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
***
* You can also post questions to a survey you created that either has no questions, or to add as additional questions to a survey. To do this, in the url request field enter: 

<ngrok_url>/api/surveys/{surveyId}/questions

Navigate to the Body tab below the request url and enter: 

`[
        {
            "questionText": "question 1",
            "questionIndex": 0
        },
        {
            "questionText": "question 2",
            "questionIndex": 1
        },
        {
            "questionText": "question 3",
            "questionIndex": 2
        },
        {
            "questionText": "question 4",
            "questionIndex": 3
        }
]`

![](http://i.imgur.com/hBkTZkL.png)


***

* To send the survey, you can do a post containing a list of phone numbers you would like the survey to be sent to. To do this, in the url request field enter: 

<ngrok_url>/api/surveys/{surveyId}/phonenumbers

Navigate to the Body tab below the request url and enter: 

`[
   "+19195555555",
   "+15159999999"
]`

![](http://i.imgur.com/edcmQRZ.png)


***

**Get:**

There are 2 GET API calls:

* To display a list of all surveys (names and ids) enter: https://f64f437e.ngrok.io/api/surveys in the postman url as a GET request, or simply enter that in your browser url. 

* To display a specific survey and its results enter: https://f64f437e.ngrok.io/api/survey/{surveyId} in the postman url as a GET request, or simply enter that in your browser url. 