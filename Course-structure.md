## Current course structure

- Read outside of class
- Questions and polls for the first hour of class
- Lab last two hours of class
- Module quiz at home

## Check on learning quizzes

A short comprehension quiz will be given online after viewing each module’s content. These quizzes will assess student comprehension of the topics covered in the content. COL quizzes are NOT intended to be extremely challenging. Rather, the goal of COL quizzes is simply to assess students’ basic comprehension of the assigned materials and provide them with feedback early and without high stakes. 

## In-class lab warm-ups

At the beginning of each in-person lab session students will complete a warm-up together as a class, along with the instructor, using a series of interactive poll questions that provide immediate feedback. These activities will not be graded; however, participating gives students an opportunity to self-assess their comprehension and ask questions. 

### Poll Everywhere

- Why are we switching from Socrative to Poll Everywhere? 
  1. We (UTHealth) have an institutional Poll Everywhere paid account.
  2. Hopefully, we won’t have to switch back and forth between Socrative, RStudio, and PowerPoint during the lab warm-up. The idea is that we will be able to embed text, R code, R results, and poll questions directly into RevealJS slides or PowerPoint. As of this writing, we are still trying to figure out the best option.

- Should we embed Poll Everywhere activities in RevealJS or PowerPoint?
  - PowerPoint is easier to work with and Poll Everywhere plays nicely/works naturally with it.
  - RevealJS displays R code nicely and can be checked into version control. It can also be displayed as a webpage.

- How do we create a roster?
  - Navigate to the participants page in Poll Everywhere.
  - There should be a bunch of people from the organization already loaded into the system.
  - We can also upload new participants by clicking the `Add participants` button, clicking the `Import` button in the dialogue box that pops up, and then following the instructions to fill out and upload the CSV template.

- How do we activate more than one activity at a time? 
  - Currently, this isn't possible.

#### Current issues

- After creating a RevealJS slide deck, Poll Everywhere activities aren't displayed when we open the slides by double-clicking the HTML file.
  - Is this because only one activity can be active at a time?
  - Is it still an issue if we serve the slides from GitHub pages?
  - Is it still an issue if we try a different embed type (i.e., Response link, PollEv page, or Live presentation view)

- How would this work in practice?
  - Open the lab warm-up in gh-pages.
  - Advance through the slides.
  - Students answer polls as the come up. But, which activities do they see? I think the active activity is based on:
    - What is showing in presenter view on on the PE website or 
    - The current PowerPoint slide the presenter is using.
    - I'm not sure that PE will recognize the activity being shown on a RevealJS slide. I guess that's what we need to figure out.
      - If we use response link, the student can complete the activity at any time, but they need to do it from inside of the RevealJS presentation. There is no QR code or anything.  Also, the results don't show on the screen. This is meant for embedding a poll in a website and having people complete it asynchronously. This isn't really what we want. 
      - If we use PollEv page, I need to individually activate each activity for it to work. That sort of defeats the purpose.
      - If we use Live presentation, I need to individually activate each activity for it to work. That sort of defeats the purpose.

- Should we turn epi3_public into a website? Students would click on links to view lab HTML files and RevealJS presentations. Test this out with one lab and one lab warm-up. test_quarto_class_website.

- Should we try out a PowerPoint alternative?
  - Add R code with Quarto or OfficeR
  - Then, add PE activities to the slide deck. Would I have to add them again from scratch each time I make a change to the R code?

## In-class labs

Each week there will be an in-class lab assignment. It will be an opportunity for students to practice applying that week’s concepts with the help of the instructor and TA. 

## Module quizzes

Each week there will be a module quiz. The module quizzes will be mixed mode (multiple choice, multiple answer, fill in the blank, short answer, essay). They will be open-book and open-note. They are designed to assess students’ comprehension of course materials and their ability to independently apply the concepts we’ve covered in the course to novel epidemiologic scenarios. 