Course lessons content 

Course content that will not be a part of the "lessons" that are cataloged on lesson pages will be flagged with

```
module-type: 'overview'
```

To ensure a sidebar populates on a course landing page - currently we need to require the following code: 
```
sidebar:
  nav:
```

Each course page requires a course slug which populates the correct left hand side bar. 

```
course: "earth-analytics"
```

## Overview materials 
Overview materials are the logistic elements of the course. We don't want them to be included in our numeric counts of lessons as they are often syllabi, assignment pages, etc. Thus they will have the tag

`overview-order: 1`

Which will be used to order them correctly on the left hand side bar. However this tag will allow us to filter them out from the lists of course modules which contain lessons. 