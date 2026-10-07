# Project Setup

1. Create two folder frontend anad backend
2. go to  frontend `cd frontend`
   - type 1` npm create vite@latest`
   - press `Y` if asked to install
   - enter`.` in project name
   - select `React` as framework from arrow key
   - select Javascript from variant
   - select Yes and press enter

 3. setup tailwind in react project   
    - install tailwind by name `npm install tailwindcss @tailwindcss/vite`
    - update vite config.js and add `"@tailwindcss/postcss"` in to pugin as below image
    ![alt text] { image-1png}
    - remove all the contents from index.css then write` @import "tailwindcss";`  top of index.css
    - In react style can be added in to html by `className` because class is a predefined keyword in react
    4. when JS  function returns directly html contents, called `compnents` 
       1. start with capital letter
       2.  it must html 
       3. must be closed at the calling time `</>`
       4. it can be used any where any time 
