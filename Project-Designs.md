# Overview
Brief thoughts on current and suggested designs.

# Log in/Sign up
- To sign up/log in, users must enter a username/email + password.
- After signing up the for the first time, the user should be logged in.
- For now, we won't worry about verifying emails.

### Current Design

Pros: Simple, minimal

Cons: Not very informative, kind of boring

<img width="574" alt="screen shot 2018-07-15 at 11 00 57 pm" src="https://user-images.githubusercontent.com/5264279/42744746-7bd9690a-8883-11e8-99cf-ca4a6f514f55.png">

### Design Suggestion #1

Pros: More informative, has some character

Cons: A bit generic-looking, doesn't set itself apart

![login](https://user-images.githubusercontent.com/5264279/42743507-523d66f0-8879-11e8-9b4c-3fecdf2862c7.png)

# Home view
- Main purpose: Track activities/tasks throughout the day
- Secondary purpose: Provide user with value in the form of helping them be more productive and find activities that will benefit them 
- Activities/tasks are grouped by categories (e.g. "Health", "Learning", "Mindfulness", etc)
- Optional: User can "favorite" or "pin" certain activities/tasks
- Optional: Suggest activities/tasks based on mental health assessment scores
- Optional: Include additional details per activity/task (such as frequency, streaks, impact on mental health)
- (Need to figure out whether it's better to call these "activities", "tasks", or "habits")

### Current Design

Pros: Lots of information on one page

Cons: Visually quite "busy", a lot to take in, a bit confusing for new users, and concept of "points" is unclear. It's also not obvious what the user is supposed to do.

<img width="922" alt="screen shot 2018-07-15 at 11 01 56 pm" src="https://user-images.githubusercontent.com/5264279/42744745-7bc36d3a-8883-11e8-953f-c58acf3962d8.png">

### Design Suggestion #1

Pros: Cleaner design, includes value of previewing analytics

Cons: Doesn't focus enough on activities, lots of whitespace around "Journal" and assessments cards

![home_rev_2](https://user-images.githubusercontent.com/5264279/42743504-51d12c74-8879-11e8-86e2-5a4610b01de4.png)

### Design Suggestion #2

Pros: Focuses primarily on activities, design has more character

Cons: Activities are not grouped in an obvious way, cards take up a lot of space. If a user had many activities, it would be difficult to navigate.

<img width="891" alt="screen shot 2018-07-15 at 9 46 55 pm" src="https://user-images.githubusercontent.com/5264279/42743457-e1092258-8878-11e8-87b8-f5a3397220be.png">

# Assessment view
- Main purpose: The user answers 8 to 10 questions each per assessment ("well-being", "anxiety", "depression")
- Might combine all 3 assessments into one for simplicity

### Current Design

Pros: Simple

Cons: Completing the assessment feels like a lot of work, it's not clear what each "option" represents until the user clicks on it

<img width="997" alt="screen shot 2018-07-15 at 11 02 24 pm" src="https://user-images.githubusercontent.com/5264279/42744744-7bacf92e-8883-11e8-853f-821c228a8873.png">

### Design Suggestion #1

Pros: Questions and options are closer together, so it's easier to tell which answer belongs to each question. Hover states indicate what each option represents.

Cons: Each question takes up a lot of space, completing the assessment may still feel like a lot of work

<img width="1332" alt="screen shot 2018-07-15 at 9 47 49 pm" src="https://user-images.githubusercontent.com/5264279/42743456-e0e8efce-8878-11e8-9749-83c282f4cb0f.png">

### Design Suggestion #2

Pros: Handling the assessments in a modal is an interesting idea

Cons: Same as above, doesn't really change the overall UX. Also not sure if using a modal is the right call.

![assestment_all_question](https://user-images.githubusercontent.com/5264279/42743514-52cd5850-8879-11e8-92c7-f3f248a4943a.png)

# Analytics view
- Main purpose: Understand relationship between daily activities and mental health
- Display trends from week to week, month to month, etc.
- Display high-impact activities (i.e. activities that have the biggest positive effect on mental health scores), common mental health issues (based on assessments), etc.

### Current Design

Pros: Lots of data is available, some good insights are presented

Cons: Design is pretty ugly, data can be hard to understand in some places. Unclear which data is useful.

<img width="837" alt="screen shot 2018-07-15 at 11 04 36 pm" src="https://user-images.githubusercontent.com/5264279/42744743-7b952042-8883-11e8-846d-d665a72bb2d2.png">

### Design Suggestion #1

Pros: Cleaner design, month by month view is nice

Cons: More or less just a re-skin of the design above without much real improvement 

![analytics_rev](https://user-images.githubusercontent.com/5264279/42743508-5261452a-8879-11e8-870b-15d4db47c98e.png)

# Reflect view
- Optional view
- Main purpose: To navigate between mental health assessments, and daily journal

### Current Design
None

### Design Suggestion #1

Pros: This could be a good place to manage mental health assessments and reflection without concerning the user with their daily activities/tasks

Cons: Not sure if this view is necessary

<img width="883" alt="screen shot 2018-07-15 at 9 48 23 pm" src="https://user-images.githubusercontent.com/5264279/42743455-e0bfeb1a-8878-11e8-8a78-2932c383c7fa.png">

# Journal view
- Main purpose: A place where the user can journal about their day
- Optional view for now

### Current Design
<img width="881" alt="screen shot 2018-07-15 at 11 07 18 pm" src="https://user-images.githubusercontent.com/5264279/42744804-e090e256-8883-11e8-8d15-67f3e345585f.png">

### Design Suggestion #1
![home_write_journal_editing](https://user-images.githubusercontent.com/5264279/42743501-515b8528-8879-11e8-82d2-cae48a474e16.png)

# Settings view
- Main purpose: The place where the user can manage their daily activities
- Activities can be "weighted" by intensity, represented by "points"
- Points may change to simple descriptions, e.g "easy", "medium", "difficult", "very difficult"

### Current Design
<img width="895" alt="screen shot 2018-07-15 at 11 08 15 pm" src="https://user-images.githubusercontent.com/5264279/42744818-fea07950-8883-11e8-83e5-f7fbbb534248.png">

### Design Suggestion #1
![task_rev](https://user-images.githubusercontent.com/5264279/42743503-51a0b6d4-8879-11e8-9402-cf9ce27d7399.png)

### Design Suggestion #2
<img width="910" alt="screen shot 2018-07-15 at 10 19 42 pm" src="https://user-images.githubusercontent.com/5264279/42744640-e013d2f8-8882-11e8-8e0d-ffdfc5844970.png">
