# 1. Who to reach when you face an issue/question,... ?

* Head of RD = AL
* Usability / functional = APR, BST, YTI, LLE
* Technical review = TDE, RIM, JEM

# 2. Process 

We are in a pull mode, not push, when a task is done in a column, use the kanban state
green= ready to go
red bullets = blocked (question) or back to dev (testing)

Stars : priority tasks have a star. It means that it has to be in the next SaaS

### RD Backlog

* Ideas : no new features 
* Status in red = for later or a meeting is needed
* Status set on green by AL or Usability (weekly meeting)

### RD Spec
* Pulled from RD Backlog by the person who created the task or by the developer who's gonna take care of it
* Writing clear functional and technical specs (see Point 3 to see how to write a good spec)
* Status in red = question
* Status set on green when both tec and func spec are well written

### RD Dev
* Pulled from RD Spec by AL or Usability. OR by the dev from RD Testing BE if task was set in red
* Development : think about the Usability Guidelines
* Tags = Hour, Day, Week or Month regarding the length of the task
* Status red = question
* Status in green = the developer has tested his development and the development meets the specifications requests

### RD Testing IN
* Pull from RD Dev by Usability India
* Testing in DB All, DB Base et DB without demo data
* Set on red = question or to send back to RD Dev
* Comments in the pad
* Set on green if no bug/issue/improvement found

### RD Testing BE
* Pull from RD Testing IN by Usability Belgium	
* Testing to see if it matches the functional specs
* After a review, it is possible that we decide to change the spec
* Set on red = question or to send back to RD Dev
* Comments in the pad
* Set on green if no bug/issue found

If red, the dev has to pull it back to RD DEV. 

### RD Merge
* 

### RD Buzz

### RD Deployed

### Cancelled


# 3. How to write a spec ?

Spec should be in English.

Template : 

**PR:**
**Compare:**
**Branch:**

**========**
**Purpose**
**=======**

**===============**
**Functional Spec**
**===============**

**==============**
**Technical Spec**
**==============**

**======**
**Review**
**======**

when testing : date + comments in bullet points
# 4. Usability Guidelines


# 5. Submitting ideas

If you have a improvement to propose, send it to the internal feedback email address (ask the usability team for it).

* Write a good mail subject because it will become the title of the task : [module] short explanation
* Motivate your idea with at least one use case. Don't say : a lot of clients are asking for it. What's important is WHY they want it.

For the moment, we do not accept new features. 

* Either we accept it right away.
* Either we set it in red because with have to discuss it
* Or we cancel it. If we forget to write a justification, feel free to ask on the chatter why we cancelled it.

The Functionnal consultant job often to say NO, or try find simple workaround (like a manuall operation), only after, to propose the SIMPLIEST customization to implement the feature (ie using a 1 day dev server action for 50EUR/month).

If the paid feature is deployed to many instances (it mean that many people are willing to pay 50EUR per month for it) then it should maybe included in standard and feedback should be used. The main goal in RD for most applications is to simplify them and make it more easy to use not to add new features. Dont get me wrong sometimes adding a feature, simplify many thing and should be done.
