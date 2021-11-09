**Week 1**

This week was mostly getting together with the team to talk about the outlook of the semester and onboard new members. Walked through our repository with our new member Fatih Akgöz and planned how we would want to implement certain aspects. 

**Week 2**

As the backend lead, I have created the backbone Django application, set up Django Rest Framework and provided other developers with directions on how to implement new APIs, possible tutorials they should follow and the file structure. A bit messy since I forgot using .gitignore but my commit can be found [here](https://github.com/bounswe/2021SpringGroup4/commit/c3a595cff0291c053d4e7088d771f8382e4651c9). Also, the backend development code lives on the backend-main branch (Issue: https://github.com/bounswe/2021SpringGroup4/issues/111).

**Week 3**

Extensively studied Django Rest Framework. Went through all the available tutorials and more detailed API documentation on their website and noting down any functionality we might need. This was 10-15 hours of work throughout the week. Additionally, I created a custom user class that extends the base user class of Django implementing Json Web Token authentication (Issue: https://github.com/bounswe/2021SpringGroup4/issues/117). After getting the login/registration services online, I created an events model and implemented the events API providing many of the necessary functionality such as adding participants, commenting and other CRUD operations. Furthermore, I integrated **coreapi** for automated documentation generation for our API(Issue: https://github.com/bounswe/2021SpringGroup4/issues/121) which also provides a convenient interface that frontend people can interact with easily. During the lab ours, I did pair programming with my team, going over the basic API creation process and answered any questions they had.


**Week 4**

Mainly worked on improving the events API, adjusting it to W3C standard and adding new functionality. Also did a pair programming session aswell, showing my team how to write custom serializers, how to implement custom validation pipelines along with custom error handling in DRF.

(Issue: https://github.com/bounswe/2021SpringGroup4/issues/124) 

(Related commit: https://github.com/bounswe/2021SpringGroup4/commit/8cfe776ce62050ad514d7792efa3fac5f3458e8f)