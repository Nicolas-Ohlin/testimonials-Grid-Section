# Frontend Mentor - Testimonials Grid Section

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Author](#author)



## Overview

This is my solution to the [Testimonials Grid Section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help me improve my coding skills by building realistic projects. 

### Screenshot

![](./screenshots/Macbook-Air-127.0.0.1%20(4).png)

### Links

- Solution URL: (https://github.com/Nicolas-Ohlin/testimonials-Grid-Section.git)
- Live Site URL: (https://nicolas-ohlin.github.io/testimonials-grid-section)

## My process
-Analyse the page
-Extract the HTML structure
-Write HTML first
-Style the page with css
-Debug with AI (copilot)

### Built with

- Semantic HTML5 markup
- CSS 
- Flexbox
- Grid view

### What I learned

Use of css min , max and clamp functions.

```css
.card-1{
    grid-column: 1/span 2;
    grid-row:1;
    background-color: var(--Purple-500);

}
.card-2{
    grid-column: 3;
    background-color: var(--Grey-500);
    grid-row:1;
}
.card-3{
    grid-column: 4;
    grid-row:1/ span 2 ;
    color: var(--Grey-500);
}
.card-4{
    grid-column: 1;
    grid-row: 2 ;
    color: var(--Grey-500);
}
.card-5{
    grid-column: 2/span 2;
    grid-row: 2 ;
    color:var(--Grey-100) ;
    background-color: var(--Dark-blue);
}

```
### Useful resources

- [resource 1](https://youtu.be/JYfiaSKeYhE) - This helped me to understand some  basics of CSS grid view!
## Author
- Frontend Mentor - [@Nicolas-Ohlin](https://www.frontendmentor.io/profile/Nicolas-Ohlin)

