Model - ft:gpt-3.5-turbo-0613:dealstreamai::84DEtAYU

**All opportunities**

Prompt config name - `ALL_OPPORTUNITIES_PROMPT`

Current Prompt text - "List all opportunities in JSON array with the following format ```[\"Value 1\", \"Value 2\",...]```"

UI screen

![Screenshot from 2023-11-29 16-03-37](https://github.com/marketplacelive/micromodels/assets/11384869/b4aa92b0-5f74-41a3-8ca8-814f6ab7f77d)

Salesforce API - List opportunities

https://dealstream-dev-ed.develop.my.salesforce.com/services/data/v{{version}}/query/?q=SELECT FIELDS(All) FROM Opportunity ORDER BY Name LIMIT 5

***

**Underperforming opportunities**

Prompt config name - UNDER_PERFORMING_OPPORTUNITIES_PROMPT

Current Prompt text - "List the name of all underperforming opportunities in JSON array with the following format [\"Value 1\", \"Value 2\",...]",

UI screen

![](https://private-user-images.githubusercontent.com/11384869/286574551-b4aa92b0-5f74-41a3-8ca8-814f6ab7f77d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDEyNTcwMTcsIm5iZiI6MTcwMTI1NjcxNywicGF0aCI6Ii8xMTM4NDg2OS8yODY1NzQ1NTEtYjRhYTkyYjAtNWY3NC00MWEzLThjYTgtODE0ZjZhYjdmNzdkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFJV05KWUFYNENTVkVINTNBJTJGMjAyMzExMjklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjMxMTI5VDExMTgzN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWYwY2YyNjY4MTRmMTkzOGQ3MmYxZGQ1OGEyOWEwNDk5MmRmN2Y3ZTBmYTg0ODMzOTgzNmM2NjRkNmI1NWJjZGImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.NjESxeGUFX_eIElBMK2TSY2DC4aHwxoqnEBL_JAT7n0)

Salesforce API - List opportunities

https://dealstream-dev-ed.develop.my.salesforce.com/services/data/v{{version}}/query/?q=SELECT FIELDS(All) FROM Opportunity ORDER BY Name LIMIT 5
***

**Stalled Stage 1 & Stage 2 Opportunites**

TBD

***

**Problem points**

Problems that the Sales Agent encountered

Prompt config name - LIST_PROBLEM_POINTS_PROMPT

Current Prompt text -  "What are the problem points in {opportunity_notes} discussions, provide maximum 5 points in short sentence in json array with the following format ```[\"Value 1\", \"Value 2\",...]```",

UI screen

![Screenshot from 2023-11-29 16-49-39](https://github.com/marketplacelive/micromodels/assets/11384869/21fd415a-c597-4f18-a46f-3e7e97462843)

Prompt used in finetune model

`Following is a set of dialogues that happened between a sales agent and a prospect from Siemens. ```{opportunity_notes}``` Based on the information given in triple quotes, what all are the problems that sales agent encountered during the Siemens opportunity.`

Salesforce API - list notes of an opportunity

https://dealstream-dev-ed.develop.my.salesforce.com/services/data/v56.0/query/?q=SELECT Date__c, Note__c  FROM Notes__c WHERE Opportunity__r.Name = 'American A_product x'
***

**Suggested solutions**

Problems encountered resolved by specific actions -> Resolution

Prompt config name - LIST_SUGGESTED_SOLUTION_PROMPT

Current Prompt text -  "List the suggested solutions for the problem points {problem_point_checkList} in {opportunity_notes} in short sentence in json array with the following format ```[\"Value 1\", \"Value 2\",...]```",

UI screen

![Screenshot from 2023-11-29 16-54-20](https://github.com/marketplacelive/micromodels/assets/11384869/82a94ba3-0a00-4a3f-bd8d-b3d870aa1731)

Prompt used in finetune model

`Following is a set of dialogues that happened between a sales agent and a prospect from Siemens. ```{opportunity_notes}``` Based on the information given in triple quotes, the following sentence describes a problems that the sales agent encountered. During our discussion, some IT team personnel showed resistance as they have begun creating an AI solution that, in their opinion, will resolve numerous problems they are facing. How should we respond?`

Salesforce API - list notes of an opportunity

https://dealstream-dev-ed.develop.my.salesforce.com/services/data/v56.0/query/?q=SELECT Date__c, Note__c  FROM Notes__c WHERE Opportunity__r.Name = 'American A_product x'

***

**Suggested actions**

Prompt config name - LIST_SUGGESTED_ACTION_PROMPT

Current Prompt text -  "List the suggested actions for the suggested solution {suggested_solution} in {opportunity_notes} in short sentence in json array with the following format ```[\"Value 1\", \"Value 2\",...]```",

UI screen

![Screenshot from 2023-11-29 16-54-55](https://github.com/marketplacelive/micromodels/assets/11384869/28d58c44-2988-4c72-b0b0-f50b5c8dbaab)

Prompt used in finetune model

TBD - not finalized - not added in fine-tuned dataset

Salesforce API - list notes of an opportunity

https://dealstream-dev-ed.develop.my.salesforce.com/services/data/v56.0/query/?q=SELECT Date__c, Note__c  FROM Notes__c WHERE Opportunity__r.Name = 'American A_product x'

**Additional Contacts**

TBD

**Email content**

TBD

**Meeting objective**

TBD
