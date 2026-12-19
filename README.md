# CS-255-Journal
Reflection
1. Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?
   
The client was DriverPass. Its owner, Liam, started the company because many students were failing their DMV driving tests and he wanted to train them better. He asked for a web-based, cloud-hosted system that combines three things in one place:

•	Online classes and practice tests.
•	Booking of on-the-road driving lessons. Each lesson is two hours and is matched to a student, a driver and a car.
•	Administration tools for the staff.

The company sells three training packages. They range from 6 to 12 hours of on-the-road driving lessons., plus an in-person lesson, access to the online class and practice tests. The system has four user roles: owner, IT officer, secretary and customer. Each role gets only the access it needs. It also records who changed each reservation, produces printable and downloadable activity reports, and connects to the DMV so DriverPass is notified when rules or sample questions change. 

2. What did you do particularly well?
   
My revision of the Use Case diagram perfectly shows how the users inherit from the user parent class, and how some users inherit other functions and attributes from each other, like customer and 3rd package customer inheriting booking of on-the-road driving lessons from the customer class.

3. If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?
   
I would revise the class diagram. Every class has an empty operations section, so the diagram shows data but not what the system does. I would add methods such as login(), resetPassword(), createReservation(), cancelReservation(), isAvailable(driver, car, slot) and generateReport(). The double-booking rule would then be visible in the design. Time and personal constraints require me to revisit this in a later time. I also want to better express the three individual packages. Packages 1 and 2 are only different in terms of the number of on-the-road lessons. during my first draft, I was going for a more, simple version, so I can better see how all the other Use Case requirements relate to one another. 

4. How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?
   
I interpret the user's needs and implement them into my system design by utilizing the business document template and listing each request. I then reverse engineered their request. I put myself in each user’s shoes and went through what steps would I have to take in order to navigate the system and achieve the end goal of each requirement. This was then translated into my Use Case Diagram. From there I used my Use Case Diagram to create my Sequence, Activity and Class diagram.
It so important to consider the user's needs when designing the system as a system is only successful if the people using it can achieve the goals the system was created to achieve in the first place. As programmers and system designers, our job is to translate what the customer wants, into requirements we can then turn into code. It is important that we get the design stage right, as it's costly in terms of time and money, to make drastic changes once coding has begun. Especially if the team is implementing a waterfall approach. 

5. How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

My approach is different depending on the project and the size of the team. But. in general, I approach designing software in stages. Where at each stage I would check back with the customer for feedback to adjust throughout the SDLC. 

The techniques and strategies I have used in the past and some that i will add to my arsenal in the future projects are:
1.	Understand the problem first. Read or listen to the client's own words and identify who the users are, what are their barriers (if improving from an existing system), and what success looks like.
2.	Write requirements that can be tested. Separate functional requirements (what the system does) from nonfunctional ones (performance, security, platform, adaptability). Give vague goals a measurable target.
3.	Write down assumptions and limitations. Doing this early gives the client a chance to correct them.
4.	Plan the work. Either with a Gantt chart or Jira.
5.	Model before building. Use UML to look at the system from different angles. Use case diagrams show who does what. Activity diagrams show the workflow for each use case. Sequence diagrams show how the tiers communicate. Class diagrams show the data and relationships.
<img width="468" height="638" alt="image" src="https://github.com/user-attachments/assets/67ff7a72-4457-4e3b-9140-f1170ffd21e9" />
