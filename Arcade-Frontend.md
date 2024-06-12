# Build, Style and CSS of the Arcades home menu design and functions

The Arcade system was built in Windows with Visual Studio Code and React as a Progressive Web application. This allows it to be saved as a shortcut and run full screen instead of in browser. It has not been tested on other Operating Systems.

"A [Progressive Web Application (PWA)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) is a web application that uses web browser APIs and features to make a cross-platform web app look like a Native one and bring the same experience. In other words, it is sort of a Native app that opens with the help of a browser. You can install it on the mobile home screen, access it offline, and receive push notifications. Among the most successful PWAs are Pinterest, Starbucks, Twitter Lite, The Washington Post, Forbes, and more.A [Progressive Web Application (PWA)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) is a web application that uses web browser APIs and features to make a cross-platform web app look like a Native one and bring the same experience. In other words, it is sort of a Native app that opens with the help of a browser. You can install it on the mobile home screen, access it offline, and receive push notifications. Among the most successful PWAs are Pinterest, Starbucks, Twitter Lite, The Washington Post, Forbes, and more." - [From inoxoft.com](https://inoxoft.com/blog/benefits-of-progressive-web-apps-pwa-advantages-and-disadvantages/) 

## Use
To use the arcade, either pull the project down to Visual Studio Code and use, code editor of choice, or gitbash from the containing files. Open a new terminal and run the terminal command "npm i". You will need two terminal windows, one in the "react-arcade" folder, and the second in the "arcadebackend" folder (found in the root menu).

The "react-arcade" terminal command is "npm run start" and is used in junction with "arcadebackend" which is run with "npm run dev" from a second terminal. 

Upon boot, the front end will be windowed. This can be fullscreened with F11, or since the front end is a Progressive Web application, it can be popped out of the window into its own shorcut by clicking the small square with the arrow coming out it in the address bar.

![pwa_popout](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/e6e099cd-ae14-4d3b-b4e8-924dc4171af6)

The user will select a maximum age rating and the menu will be populated. the objects can be scrolled left or right with both the arrow keys (joystick 2) and the "A" and "D" keys (joystick 1). Enter and its associated arcade button begin the game.

Currently, the 2 games require different exit methods. Snow Slam requires exiting from the in-game menu, and ScaredKrow uses the kill command "ESC" and "X" and their corresponding arcade buttons.

There is no way to return to the age select or refresh from the arcade controls at this time. To refresh the screen and return to the age select, it must be done with F5 or the refresh button in the browser. 

## Design Approach

The brief was to make a menu as the first point of contact for the user. This menu should clearly telegraph the current highlighted game, how to navigate the game, and how to play the game.

The idea behind the design was a simple carousel that would accept joystick inputs to scroll left or right and would launch the game when pressing the start or enter button. Inspiration was from experiences playing the Playstation demo discs as well as an exploration of the current open-source arcade systems online, like CoinOps and Retropi.

Styling was themed on the modern take of the "80s arcade" look, with plenty of neon and pseudo-3D images. There was a want to have it animated and functional. to have character of its own.   
![92aee6fd-fa88-4e76-bc22-a52ccbe05197](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/c0540e03-a81d-4c07-bf04-c7e935b2bae0)
![fe770e47-8e0b-4334-aa2e-84ff04d5fd85](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/34f37210-470b-4cbf-af20-5bc693ddff3f)

There were a few premade carousel designs by they were very difficult to work with.
https://codepen.io/jh3y/pen/PovoorJ

The neon title image was made up in photoshop. It is a PNG so can be scaled without pixelation. I used part of the tutorial found [here](https://design.tutsplus.com/tutorials/how-to-create-a-realistic-neon-light-text-effect-in-adobe-photoshop--cms-23250).

![89b9dbb6-41e8-45b0-ad73-396c616198f7](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/8bcc9d1c-e4bf-4ba8-939d-e018f3121e5f)

![851f4d21-8a8b-472f-8b1b-0988bce4d68d](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/5661a1c2-3439-452b-81be-8b18a191203e)

The original Carousel looked great with the CSS content tag but would not display any game information or allow for any resizing.

![a8f8c085-0b32-456a-ae5e-84db6ec08a69](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/84fd75b1-04c9-408b-994a-194a9f62d8e0)

![7314f2d0-ee57-4f54-ba4b-986da5e4a74e](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/d6913d2b-8f0b-46bc-9ba1-075865831740)

![c6c45e64-19ce-47b4-8bcc-164e3e002562](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/64fbc166-a0eb-47f8-90fe-3af37e22ad51)

![8c593351-243d-4616-9238-0cb13b2ab114](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/873067cd-1feb-4834-9ce7-fa6a5ef5abb9)

![8213fc92-fbcd-40c0-b7a8-dce0544f5bcd](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/f505223c-ddeb-4365-b63f-267de26b175b)

![77cbfe81-ea56-46d3-bf12-2eab1c0f7d4f](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/d7bda66a-6f11-49ef-a330-9beee62505ae)

The carousel was ditched and rebuilt from the ground up, backend first. It has no current animations, and the game images are hardcoded. the future feature is to have the menu and images auto-populate when a new game is uploaded. 

## Code and Features

The code is split into several pages. the file is in the source labelled "react-arcade". this is run as a front end with npm run start. It reads the games from the "move" folder in the root.

### ageform.jsx

ageform is the first object to appear. it allows the user to select a maximum age rating from the standard ESRB ratings, and populates the menu select with the appropriate game titles. It then closes when an option is made.

### button.jsx

button contains the method to launch the games.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/cbf5c05d-4c54-490d-a397-626222030ba9)

### Carousel.jsx
Carousel contains the current hardcoded images:

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/c2d64b7b-e242-4ba7-a5f9-70a0c1cc3345)

The array containing the games:

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/fa9d8252-ccfa-4d37-85ef-14d8e7b6b9f0)


The currently selected game path:

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/e96d30b3-313a-4009-a287-a1c78c2d4548)

The key presses:

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/c8782a30-fe90-4631-97a3-8ac67ba2b9b9)

and the display itself.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/46a642d7-8ea7-427e-a2c7-4f46b2edb5e9)

The buttons are included but are actually hidden for the design. They function as buttons should but have no visual element.  

### Game-item.jsx: 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/ea9faece-b882-4a87-b9e9-8609f1a1e0cb)

### Game.jsx
Game.jsx contains commented-out code. This actually contains the games title. This is an element that may want to be used later but for staging was left hidden and commented out as titles were used in-image, but there is still the functionality to finish this feature later.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/91c6e6a6-7b6e-4b9b-a9eb-d2dc6863c3c7)

All of these images are from the production staging, meaning they are still being 'pruned' of code here and there.

## App.css

The choice for a separate style sheet over inline styling was a choice of familiarity. The styling for the project contains some neat animations, such and the flickering of the borders and text to produce a neon light effect, the how-to can be found [here](https://css-tricks.com/how-to-create-neon-text-with-css/).

### @Import
the only @import is for a google font, "AudioWide" which is the header font and age select.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/5c2183d6-14d8-4396-9265-4fa6cf40d6f5)

### body{} 
body{} has a black background and a .gif image. the reason for the black background is when the Application was loaded on the large screen, the .gif did not reach the top and bottom 100%, and as a result a small white line was visible at the bottom. The black background remedies this. background-repeat: no repeat means that the image is laid over only once, and does not fill gas with repetitions of itself. "cover" means the image fills the div without warping. "overflow:hidden" turns off the scroll bars, as some elements may stretch on different sized screens, resulting in scroll bars that will move the application page up and down with joystick inputs. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/a2e8f320-1b53-4114-8341-c0272332a0ad)

### .shader{} 
.shader{} is a low opacity layer placed over the body and under everything else to act as a dimmer for the .gif. Its "View Height" (vh) and "View Width" (vw) are set to 100% to cover the whole application, and the z-index placing it as close to the body as possible, under all other elements. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/8bab4467-4a31-409b-a3af-ee940cdafc78)

### .OPA{}
.OPA{} is the styling for the Otago Polytechnic Arcade banner. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/cf39669d-7416-44dd-8aa3-31a36debf457)

### .agecheck{}
.ageCheck{} governs the styling of the initial age check box. its styling keeps it in the centre of the application, and the border is made to look like glowing neon tubing. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/f471d739-2400-4723-809e-3114f7ed8091)

### .ynButton{}
.ynButton{} has minimal styling, just enough to keep it off the border. .loading{} hides a div that contains a place holder that may be used in future and was therefore not deleted.
 
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/de702d3c-93e7-468c-aa6b-e63ccaa177fa)

### h2{} 
h2{} contains a "flicker" animation, which can be found in  a keyframe at the bottom of the style sheet. the font is sized in "rem", which can be read about [here](https://elementor.com/blog/what-is-rem-in-css/?utm_source=google&utm_medium=cpc&utm_campaign=13060922353&utm_term=&gad_source=1&gclid=EAIaIQobChMI-KWJ1eTDhgMVEGoPAh3xkR79EAAYASAAEgJt7_D_BwE) .
It also uses the Audiowide font imported from google fonts earlier, which dictated the font weight and style.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/641ab7ee-29c7-4f40-b186-4a0c81f850c8)

### @keyframe
The key frame is at the bottom of the stylesheet. These are used like methods and are kept separate for readability. It cycles through opacities to create a flickering effect. This can be reused on buttons or other divs by adding "animation: flicker 3s infinite alternate;". 3s sets the speed of the loop animation. and it is set to continue infinitely. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/3427d409-6498-4979-9d25-4056b348b39c)

### #gameinfo{}
#gameinfo{} is the div on App.js that contains the age form, the game select carousel, and the hidden loading div. its given a padding of 1% all around just to keep everything off the screen edges.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/69ab0879-cd36-434a-946c-3c54ec6213e2)

### .gameSelector{}
.gameSelector is the div on the Carousel.jsx that contains the previous, next, and launch buttons along with the gameTile element. It is positioned in the middle of the parent div, and the space-around setting evenly spaces everything around it, hence the name. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/662191a4-b265-42c5-8dc3-b658dfd8f9f9)

### .prevButton{}, .nextButton{} and .lauchBar{}
the 3 buttons in the div are hidden, but remain functional. They are kept as three separate entities to allow them to be styled individually in the future. 
 
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/b81d87eb-6d3f-404a-858e-55a6cc5fd46b)


### .game-item{}
.game-item{} is the styling for the unused title bar. The commented out code provides a look into the syling methods of the designer, using contrasting colour to build and block before applying final styles. when the code is reinstated, the title container will appear above the games image.

With the the code commented out:

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/85523f19-f85b-4ca2-85d9-7a982cffd18d)

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/e5be43b8-8bd7-48b3-b11a-0b7dec7b0801)

and with the code reinstated:

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/769c11bc-6ce2-4fd4-a8e0-a36260f7630c)

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/025f96ff-13b8-4032-8f44-594ac474e2a1)

### .gameTile{} and .gameTile img{}
.gameTile{} is the img container, and is styled to stay in the centre and a locked size, which dictates the size of the image.
.gameTile img{} sets the size of the image, but it is constrained within the .gameTile{} area.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/a554a243-3418-445d-a104-6daf10b2a183)

### .gameImg{}
Finally .gameImg{} styles the area the image sits in, and allows for a border to be placed and overlay the image, rather than sharing a container and having the harsh edge of the image override the border. This lets the "glow" of the neon effect bleed over the image.The border is the same styling as .ageCheck{}.

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/ef56f674-134a-4e78-8647-0e84222c3401)

## Current Look

The client has requested that there are to be  directional chevrons indicating the user can scroll left or right. this is logged as a future feature [#120](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/120).
 
![dff4e5cf-e667-4649-9a7a-6594bb81cec7](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/2c68668e-23a0-42e4-8e5e-9934f08c25eb)

![f487f2aa-3b22-4e37-bc14-a8a6aa8e5a9e](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677423/009e621e-f533-4e5e-95b5-f5c75edf0667)


