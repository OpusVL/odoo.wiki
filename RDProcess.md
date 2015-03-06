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
* Pulled from RD Spec by AL or Usability. OR by the dev from RD Testing BE/RD Merge if task was set in red.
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
* Last technical review
* Status set in green by TDE or RIM
* If red : check the PR and send it back to Dev if necessary

### RD Buzz
* Marketing departement posts on social networks
* Big changes become a blog post
* Little changes must be tweeted (even some technical stuff)

### RD Deployed
* When it has been merged in master

### Cancelled
* Tasks that are not validated are cancelled, not deleted
* The reason is often given in the chatter

# 3. How to write a spec ?

* Add links of the branch in odoo/dev and the compare link
* Functional Spec : explain what is the purpose of the task and try to be as clear as possible in specs (even for functional).
* For « big » changes, we need something clear to make the buzz
* Technical Spec : explain how you are going to do this. The technical code doesn't belong to the pad
* Do not change the spec once it has been validated, unless it has been approved in the chatter. 
* Do not delete the text written by somebody else otherwise you lose track of the spec. Cross the text and explain why it has been removed.
* If you add a text : put your trigram in front of it and explain the reason why.
* Deadline : When do you think the development will be done. Keep it up to date.
* Specific tags : Informing a reason. example : accounting V9, refactoring, Bug, Quickstart, ReleaseNotes, meetingXXX if blocked.
* Stars : Tasks with a star are urgent/very important
* Spec should be in English.

### Template : 

Name : [Module] Task name      

PR :    
Compare :     
Branch :     

**=======**     
**Purpose**     
**=======**  

Why did I create this task ?

**=============**    
**Functional Spec**    
**=============**    

What is needed to be done
Mockups

**============**    
**Technical Spec**     
**============**    

How is it going to be done. No code, only some hints of what you will do.

**======**    
**Review**       
**======**    

When testing : date + comments in bullet points

# 4. Usability Guidelines

* For each screen that is designed, think about the general flow
- Functionals know better the general flows, don't hesitate to ask questions
- How would you rate the user experience ? Why ?
- Help the dev during the whole process

* Ask yourself : 
- What is the purpose of the task ?
- At first, don't think about technical limitation
- Would a non-educated person be able to use what you are developing ?
- Is this button/field necessary ?

* Think of all possible cases (multi companies, only one module installed or many...)

* Think global : cultural differences, country laws... for example for the sale prices (tax included or excluded). Use American English

### Main Application

An application is a feature that can be used and installed alone. It depends on none other feature. It corresponds to a particular need. For instance,  I need an application to sale products.

### Check list for main app

* Choose a pertinent business name 
* Select 2-3 keywords to describe the application 
* To be available as main app, “application” field is true
* Select a category (generally corresponding to main menu, main application)
* Describe the feature in a manifest (screenshot and description)
* Link an icon

### Features/Options

Available from Settings/Configuration/Apps, the option is a feature linked to a main application. The option will add a feature or some field to the main application. It is business linked. For example, pricelists are linked to the purchase and the sale application.

### Check list for features/options

* Choose a pertinent business name. Include it in an existing separator/label
* Describe it by a sentence “Use pricelists to adapt your price per customers”. Capital letter then minus
* Full description in a tootltip
* Does it need a configuration ? (e.g. Google Sync)
        *For wizard, add the field inline (purchase max validation)
        *For external apps (google), add clear procedure + links in the wizard

### Installation/onboarding
The Application must be directly usable, and easy to use. Guide the user a maximum to help him through first clicks to achieve a business flow.

* Jump to the right menu
Exception : if the option call a wizard (avoid it when possible)
The user must directly be in the context where he will work everyday
Use a menu tip to explain the user what to do
Guide the user by highlighting buttons (next step = red button)

* List/kanban or form ? Generally, the user jumps to a list or a kanban 
Use a gallery for context (project, sales team, …)
Use a kanban if a business process is used for this feature (e.g. opportunities)
show columns in background
let the quick create available 
Use a list in other case
Use exceptionally a form if the everyday use is a one click need (e.g, order a lunch)
the user has to click in one button and then it is done neither more nor less

### Create the first record : form view guidelines

Generally the user starts from a list or a kanban, when clicking on create, he gets a form. 

* The form view should be as close as possible from the real business document (e.g. a sale order)
* Use less field as possible. In a sale order just enter a customer and order line. Other info should be precompleted by default value (warehouse, pricelist, …) 
- Hide secondary fields in an option or in tabs
- The next step should always be red (save)

### Save the first record

Page view
* Once the form is saved, state button must be highlighted (always guide the user)
* Prefer link near linked field than an action button (e.g, create employee button near applicant’s name) 
* Always display the next step (task in project)

### Test/Analyse the first record

* If possible, the end of the flow should lead to a feedback. The user needs to test for himself or get a feedback on what he did. For instance, statistics from survey, or send email to himself and check the rendering. 
* Do some tests throughout the development (in RD Dev)
- DB_ALL, DB_Base and empty
- Admin and regular users
* Be sure you didn't break anything else
* If you have some doubts, don't hesitate to ask questions

### Configuration

The configuration must be minimalist. Use m2o to quick add some information (tag, contacts, …). Hide some useless menu in technical group (technical menu can be hidden).

To avoid too much configuration 
* Create data only if fits up to 95% of business needs (stage, survey, …)
* Object with 2 columns, make them available in creation in m2o to hide the menu

### Tests and demo data
The new apps/feature must be tested and some demo data are good to help the user understanding the application.

Demo data must :
* Cover the whole features
* Be enough, adequate (in a kanban, some in each column)
* Coherent (if an opportunity is in negociation, it must be linked to a customer and having an history which is useless in “new” stage)
* Be complete (a partner is not only a name, it is a logo, an address, ...)

### Access rights

Check that the feature is usable by a user or a manager. You have different choices

* For a new application, add users and manager rights 
- user: can use the app day to day
- manager: can configure the application
* New fields or new feature, add rights in existing application rights 
* Make it clean on the user form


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