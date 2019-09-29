Summary: Last lesson we had a brief introduction to Design Patterns, in the first part of the lesson we studied behavioral patterns such as Observer and Chain of Responsibility, how they work and the professor gave us a good example of each of the them. The second part was a interesting one because we studied all related to Quality Software and this is new whole world of thins we did not know, we finished this topic. 

**Observer**

This pattern defines a dependency one to many, if an object changes its state other ones connected to them will change in the same way 

When an object changes all the element connected to them will be notify and they can have two actions **1. Just receive the notification** or **2. By that notification can execute a specific function**

One does not know how many are connected to them 

Other ones do not know how many are connected 

**Consequences**
 
Unboned the subject from the observer 

Erased dependency 

Massive communication

![i_13 1](https://user-images.githubusercontent.com/18080793/65823033-d3f3d200-e20b-11e9-9a7f-8dad2ad69708.gif)

**Chain of responsibility**

Avoid the bone between the one who sends the message and the one who receive the same

When a client sends a message to the client, it will pass through different elements in the chain to receive that message
 
It is a communication one to many (like a call center), because no matter which element of the chain respond it

**Consequences** 

Reduce coupling 

Emitter and receptor a free to known 

Flexibility to assign jobs

Maybe a package/message could not be receiving


**HOW TO SELECT A DESIGN PATTERN?**

Do not force it, maybe a problem cannot be solving with one of them

Flexibility 

![i_13 2](https://user-images.githubusercontent.com/18080793/65823034-d6562c00-e20b-11e9-9d5d-3c507e3d2871.gif)


**Software and Quality**

Means Quality in the process and product

QA and QC are essentials to guarantee the success of one product 

![i_13 3](https://user-images.githubusercontent.com/18080793/65823433-8bd8ad80-e213-11e9-9341-a94592c01f53.gif)

**Testing** 

Process to identify mistakes in a software 

Last stage in software development process

Testing is cost

Test Driven Design: Codify the simulations before execute with real code 


![i_13 4](https://user-images.githubusercontent.com/18080793/65823434-8e3b0780-e213-11e9-99ed-1f458d1a341e.gif)


**There are different levels of testing**

Unit testing

Integration testing

Component Interface testing

System testing



**UNIT TSTING**

Is in a white box
 
Test modules

To improve software quality

One piece of the code to invoke other ones to check their good development


**A GOOD UNIT TESTING**

Automized 

Easy to implement

Once written

Chance to use them

Quick


**There are a collection of unit testing frameworks for C++** 

![i_13 5](https://user-images.githubusercontent.com/18080793/65823638-343c4100-e217-11e9-8509-ed236a06e479.gif)

**What is quality?**

ISO (International Standard Organization)

Is the measure in which a set of characteristics have with one product objectives


**Functional Requirement: Something I can do with the software**

**Non-Functional Requirement: Related with quality** 

ISO/ IEC 9126-1 Software Quality related with QC

It creates the bases to develop a software

Quality model

Internal metrics



**External Metrics**

**Quality in use metrics** 


**Define internal attributes (code, architecture, software, static attributes**)

**External attributes (how the software works under a set of parameters**) 

![i_13 6](https://user-images.githubusercontent.com/18080793/65823828-bed26f80-e21a-11e9-89d6-56c6cd4d0f1d.gif)

Metrics must be stablished in order to evaluate each quality

**A NEW SYSTEM**

Easy to control

Clear design

It could be solved easily

Anyone is afraid to the system


**With time**

Estimations can not be realistic 

Bad decisions in the development process

Software starts degrading


**Things change**

High complexity

Low maintainability

Changes are expensive

Mystery

Nobody wants to touch them  



