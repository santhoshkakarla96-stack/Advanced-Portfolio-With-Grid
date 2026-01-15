# My Portfolio Website

A simple portfolio website built while learning CSS Grid, Flexbox, and CSS animations.

## What I Learned

This project helped me learn:

1. **CSS Grid** - For creating responsive layouts
2. **Flexbox** - For aligning items
3. **CSS Variables** - For easy theming
4. **CSS Animations** - Simple hover effects and transitions
5. **BEM Methodology** - For organizing CSS classes
6. **Responsive Design** - Mobile-first approach

## Project Structure

```
portfolio/
├── index.html          
├── css/
│   ├── main.css        
│   ├── layout.css      
│   └── animations.css  
├── js/
│   └── theme-switcher.js  
├── screenshots/
└── README.md
```

## CSS Techniques Used

### CSS Grid Example
```css
.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}
```

### CSS Variables Example
```css
:root {
  --primary-color: ;
  --secondary-color: ;
  --accent-color: ;
}
```

### BEM Naming Example
```css
.project-card { }           
.project-card__image { }    
.project-card__title { }    
```

## How to Run

1. Download the files
2. Open `index.html` in your browser
3. Click the theme button to toggle dark/light mode

## Features

-  Responsive design (works on mobile and desktop)
-  Dark/Light theme toggle
-  Smooth hover animations
-  CSS Grid portfolio layout
-  Flexbox navigation
-  Contact form

## Author

Santhosh Kakarla - Web Development Student
