# Welcome to SWE 573 Course Wiki
I added my project requirements. You can navigate to the requirements elicitation from the right menu.

I will document all the increments during swe 573 course here.

## Week 1
I read articles about philosophy of wiki, wiki format and usage of github.
I become familiar with the environment and made my first commit.
Unfortunately my company blocked access to github. What is worse, my own personal computer had problems at the same time.

### About the wikidata
Wiki data provides a template for data entry about any topic. For example, for a human, there are fields related to being a human such as birth date, name, occupation etc. For a war, there are Belligerents, data, location and result. In other words, it provides a template for data entry and retrival.
With wiki data API, any developer can retrieve current data by providing inputs.
#### Query Builder
The wikidata query builder enables search data in a structured way. All the wiki entries use the standard format, thus it enables anyone to filter the data. All the data entries with related field can be listed. For example, the country Italy is listed in the wiki entries can be found the link below.

https://w.wiki/4wBL
https://query.wikidata.org/querybuilder/?uselang=en&query=%7B%22conditions%22%3A%5B%7B%22propertyId%22%3A%22P17%22%2C%22propertyDataType%22%3A%22wikibase-item%22%2C%22propertyValueRelation%22%3A%22matching%22%2C%22referenceRelation%22%3A%22regardless%22%2C%22value%22%3A%22Q38%22%2C%22subclasses%22%3Atrue%2C%22conditionRelation%22%3Anull%2C%22negate%22%3Afalse%7D%5D%2C%22limit%22%3A100%2C%22useLimit%22%3Atrue%2C%22omitLabels%22%3Afalse%7D 

## Week 2
I followed the guide to install django in my local computer.
I needed to install postgresql server to my local computer. I uses pip3 commands to install postgresql. It required java. I installed java but despite all the efforts, I could not configure java local variable.
I switched to brew commands to install postgresql. It worked. I used my admin username and set a password to postgresql. I used the same initials in djangogirls wizard. It worked in local.

I could not deploy the code to pythonanywhere server. 

## Requirements elicitation
I have analyzed online learning portals such as udemy, coursera and udacity. I have talked with a friend who is a teacher. Also I have searched the internet about educators and psychiatrist.
There should be some preliminary tests to know candidate. The tests can be general, specific topic and/or psychological. In other words, providing predefined path to all attendees probably is not an optimal way. Education professionals should be involved in the elicitation process. 
### General appetite tests 
There can be IQ, general appetite and verbal tests to identify a student to provide a special content to him or her. The tests can vary according to candidate student's age, education level. For example, if the candidate is high school graduate and 30 years old, the general appetite test is specialized to determine candidate's level. A master level candidate can face with another tests and so on. 
### Psychological tests
According to the psychiatrists, some people are introverted, extroverted and some are ambivert. Knowing the personality of the student can enable the software to provide specialized content or guidance. For example, if the person is introverted, the software can suggest much more reading or individual study suggestions and less social interaction. If the person is extroverted the software can suggest chatting and social interaction. The content can vary according to personality tests. Moreover, a psychiatrist can make an interview too. According to interview result and personality test, the specialized content can be shown to the candidate. Again, this design process more related with education professionals not IT professionals.
### Content special test
Suppose you are designing a python course. If a person knows mathematics very well, knows another programming language but new to python. Does the person will face the same course content with a person whose math level is limited, do not know any programming language? of course not. Also he former person's requirements from the interaction in the class is different than the later one. 
## learning portal limitations
I can design portals but teaching is something different. Teaching requires pedagogic formation academic skills. When I checked toptal and turing web portals, I realized that filtering candidates are crucial. 
## quizlet site
quizlet can be a good example for question preparation. In other words, test question preparation in a system like quizlet can be a good idea for preparing IQ, verbal, content specific tests.