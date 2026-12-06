# Ex09 Event Registration Web Application
# Date:06/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
/Home page/
index.html
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-plus" ><div class="group" ></div>
<div class="text-wrapper" >ANNUAL SPORTS MEET</div>
<div class="div" ><div class="group-2" ></div>
<div class="group-3" ></div></div>
<div class="div-wrapper" ><div class="text-wrapper-2" >LOGIN</div></div>
<div class="div-wrapper" ><div class="text-wrapper-2" >LOGIN</div></div>
<div class="text-wrapper-3" >REGISTER</div></div>
</body>
</html>

```
CSS
global.css
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}

```
stylr.css
```
.iphone-plus {
  border: 8px solid;
  border-color: #000000;
  width: 100%;
  min-width: 428px;
  min-height: 926px;
  position: relative;
}

.iphone-plus .group {
  position: absolute;
  top: 47px;
  left: 17px;
  width: 411px;
  height: 119px;
  background-image: url(./img/screenshot-2026-12-05-201004-1.png);
  background-size: 100% 100%;
}

.iphone-plus .text-wrapper {
  position: absolute;
  top: 184px;
  left: calc(50.00% - 168px);
  width: 354px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .div {
  position: absolute;
  width: 208px;
  height: 240px;
  top: 293px;
  left: 114px;
  display: flex;
  flex-direction: column;
  gap: 70.2px;
}

.iphone-plus .group-2 {
  height: 84.89px;
  border-radius: 12px;
  background:
    linear-gradient(0deg, rgba(0, 0, 0, 0.2) 0%, rgba(0, 0, 0, 0.2) 100%),
    linear-gradient(0deg, rgba(71, 78, 141, 1) 0%, rgba(71, 78, 141, 1) 100%);
}

.iphone-plus .group-3 {
  margin-left: 0;
  height: 84.89px;
  border-radius: 12px;
  background:
    linear-gradient(0deg, rgba(0, 0, 0, 0.2) 0%, rgba(0, 0, 0, 0.2) 100%),
    linear-gradient(0deg, rgba(71, 78, 141, 1) 0%, rgba(71, 78, 141, 1) 100%);
}

.iphone-plus .div-wrapper {
  position: absolute;
  top: 318px;
  left: calc(50.00% - 49px);
  width: 185px;
  height: 65px;
  display: flex;
  justify-content: center;
}

.iphone-plus .text-wrapper-2 {
  width: 183px;
  height: 65px;
  margin-left: -2px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .text-wrapper-3 {
  position: absolute;
  top: 463px;
  left: 135px;
  width: 160px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

```
/EVENTS page/
index.html
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-plus" ><div class="text-wrapper" >SPORTS DAY EVENTS</div>
<p class="CRICKET-VOLLEY-BALL" >*CRICKET<br/><br/>*VOLLEY BALL<br/><br/>*FOOT BALL<br/><br/>*KABBADI<br/><br/>*KHO KHO<br/><br/>*BASKET BALL<br/><br/>*HOCKEY</p></div>
</body>
</html>
```
CSS
global.css
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Merriweather-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Merriweather-Regular";
  src: local("Merriweather-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Mogra-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Mogra-Regular";
  src: local("Mogra-Regular");
}

```
style.css
```
.iphone-plus {
  border: 8px solid;
  border-color: #000000;
  background-image: url(./img/iphone-14-plus-2.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 428px;
  min-height: 926px;
  display: flex;
  flex-direction: column;
  gap: 59.6px;
}

.iphone-plus .text-wrapper {
  margin-left: 33px;
  width: 362px;
  height: 122px;
  margin-top: 40px;
  font-family: "Merriweather-Regular", Helvetica;
  font-weight: 400;
  color: #98085e;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .CRICKET-VOLLEY-BALL {
  margin-left: 19.2px;
  width: 282.05px;
  height: 532.5px;
  transform: rotate(0.26deg);
  font-family: "Mogra-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

```

\EVENT REGISTRATION page\
index.html
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-plus" ><div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="group" ></div>
<div class="div" ></div>
<div class="group-2" ></div>
<div class="group-3" ></div>
<div class="text-wrapper-2" >NAME :</div>
<div class="group-4" ></div>
<div class="group-5" ></div>
<div class="text-wrapper-3" >AGE:</div>
<div class="text-wrapper-4" >GENDER :</div>
<div class="text-wrapper-5" >REGISTER NO:</div>
<div class="text-wrapper-6" >DEPARTMENT:</div>
<div class="text-wrapper-7" >EVENTS TO REGISTER:</div></div>
</body>
</html>
```
CSS

```
/* iPhone 14 Plus - 3 */

box-sizing: border-box;

position: relative;
width: 424px;
height: 926px;

background: url(Шаблон пустой.jpg);
border: 8px solid #000000;
border-radius: 45px;


/* EVENT REGISTRATION FORM */

position: absolute;
width: 271px;
height: 127px;
left: 75px;
top: 143px;

font-family: 'Merienda One';
font-style: normal;
font-weight: 400;
font-size: 36px;
line-height: 52px;

color: #000000;



/* Group 9 */

position: absolute;
width: 339px;
height: 79px;
left: 46px;
top: 343px;



/* Rectangle 2 */

position: absolute;
width: 339px;
height: 79px;
left: 46px;
top: 343px;

background: #FFE4E4;
border-radius: 12px;


/* Group 10 */

position: absolute;
width: 333px;
height: 79px;
left: 52px;
top: 731px;



/* Rectangle 2 */

position: absolute;
width: 333px;
height: 79px;
left: 52px;
top: 731px;

background: #FFE4E4;
border-radius: 12px;


/* Group 7 */

position: absolute;
width: 333px;
height: 79px;
left: 52px;
top: 628px;



/* Rectangle 3 */

position: absolute;
width: 333px;
height: 79px;
left: 52px;
top: 628px;

background: #FFE4E4;
border-radius: 12px;


/* Group 8 */

position: absolute;
width: 339px;
height: 79px;
left: 46px;
top: 525px;



/* Rectangle 3 */

position: absolute;
width: 339px;
height: 79px;
left: 46px;
top: 525px;

background: #FFE4E4;
border-radius: 12px;


/* NAME : */

position: absolute;
width: 148px;
height: 38px;
left: 63px;
top: 364px;

font-family: 'Mitr';
font-style: normal;
font-weight: 400;
font-size: 24px;
line-height: 38px;
/* identical to box height */

color: #000000;



/* Group 11 */

position: absolute;
width: 140px;
height: 62px;
left: 52px;
top: 443px;



/* Rectangle 4 */

position: absolute;
width: 140px;
height: 62px;
left: 52px;
top: 443px;

background: #FFE5E5;
border-radius: 12px;


/* Group 12 */

position: absolute;
width: 155px;
height: 62px;
left: 230px;
top: 453px;



/* Rectangle 4 */

position: absolute;
width: 155px;
height: 62px;
left: 230px;
top: 453px;

background: #FFE5E5;
border-radius: 12px;


/* AGE: */

position: absolute;
width: 91px;
height: 42px;
left: 69px;
top: 463px;

font-family: 'Mirza';
font-style: normal;
font-weight: 400;
font-size: 32px;
line-height: 38px;

color: #000000;



/* GENDER : */

position: absolute;
width: 160px;
height: 88px;
left: 241px;
top: 463px;

font-family: 'Mirza';
font-style: normal;
font-weight: 400;
font-size: 32px;
line-height: 38px;

color: #000000;



/* REGISTER NO: */

position: absolute;
width: 180px;
height: 63px;
left: 63px;
top: 551px;

font-family: 'Mirza';
font-style: normal;
font-weight: 400;
font-size: 32px;
line-height: 38px;

color: #000000;



/* DEPARTMENT: */

position: absolute;
width: 222px;
height: 64px;
left: 63px;
top: 647px;

font-family: 'Mirza';
font-style: normal;
font-weight: 400;
font-size: 36px;
line-height: 43px;

color: #000000;



/* EVENTS TO REGISTER: */

position: absolute;
width: 183px;
height: 67px;
left: 69px;
top: 743px;

font-family: 'Mirza';
font-style: normal;
font-weight: 400;
font-size: 32px;
line-height: 38px;

color: #000000;
```

\CONTACTUS page\
index.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thank You - Sports Event</title>
    <link rel="stylesheet" href="thankyou.css">
</head>
<body>

    <div class="phone">

        <img src="Screenshot 2026-12-05 201004.png"
             class="college-header">

        <h1>THANK YOU !</h1>

        <p class="message">
            WE ARE ALL EAGERLY WAITING
            FOR YOUR PARTICIPATION IN
            THE SPORTS EVENT...
        </p>

        <h2>CONTACT US</h2>

        <p class="contact">
            EMAIL: saveetha123@gmail.com<br>
            PHONE : 8907654321<br>
            ADDRESS: Saveetha Nagar, Chennai.
        </p>

    </div>

</body>
</html>

```
CSS
```
/* iPhone 14 Plus - 4 */

box-sizing: border-box;

position: relative;
width: 428px;
height: 926px;

background: url(707768897736287879.jpg);
border: 8px solid #000000;
border-radius: 45px;


/* Group 14 */

position: absolute;
width: 411px;
height: 119px;
left: 17px;
top: 53px;



/* Screenshot 2026-12-05 201004 1 */

position: absolute;
width: 411px;
height: 119px;
left: 17px;
top: 53px;

background: url(Screenshot 2026-12-05 201004.png);


/* THANK YOU ! */

position: absolute;
width: 325px;
height: 89px;
left: 47px;
top: 202px;

font-family: 'Mochiy Pop P One';
font-style: normal;
font-weight: 400;
font-size: 40px;
line-height: 58px;

color: #FFFFFF;



/* WE ARE ALL EAGERLY WAITING FOR YOUR PARTICIPATION IN THE SPORTS EVENT... */

position: absolute;
width: 339px;
height: 211px;
left: calc(50% - 339px/2 + 2.5px);
top: 317px;

font-family: 'Monomaniac One';
font-style: normal;
font-weight: 400;
font-size: 36px;
line-height: 52px;

color: #FFFFFF;



/* CONTACT US */

position: absolute;
width: 294px;
height: 58px;
left: 47px;
top: 587px;

font-family: 'Mochiy Pop P One';
font-style: normal;
font-weight: 400;
font-size: 36px;
line-height: 52px;

color: #000000;



/* EMAIL: saveetha123@gmail.com PHONE : 8907654321 ADDRESS: Saveetha Nagr, Chennai. */

position: absolute;
width: 377px;
height: 171px;
left: 8px;
top: 679px;

font-family: 'Mitr';
font-style: normal;
font-weight: 400;
font-size: 24px;
line-height: 38px;

color: #000000;


```
# OUTPUT:

![alt text](<Screenshot 2026-12-06 151828.png>)

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
