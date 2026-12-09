# Ex.05 Complex Problem: Restaurant Website
## Date:9/12/2026
## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
 <html>
    <head>
        <title>Menu</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <div class="menu">
        <h1>Maybell</h1>
        <h2>Life tastes better with good food</h2>
        <p class="quote">"Nothing brings people together like good food"</p>
        <p class="description">"Fresh ingredients,bold flavors,made from scratch every day"</p>
    <div class="images">
        <img src="interior.jpg" alt="Restaurant interior">
        <img src="exterior.jpg" alt="Restaurant exterior">
        </div>

    </div>

    
    <footer>
        &copy;Deepalakshmi S(26014071)
    </footer>

</body>
</html>
        
home.css

body 
{
    margin: 0;
    background-image: url("logo.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family: Arial;
    color: whitesmoke;
}


header
{
    background-color:whitesmoke;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a
{
    color:black ;
    font-family: "Times New Roman";
    text-decoration: none;
    font-size: 20px;
    font-weight: bold;
}


.menu 
{
    padding: 30px;
}


h1
{
    font-size: 70px;
    color: lightgray;
    margin: 0;
    font-weight: bold;
}


h2
{
    font-size: 35px;
    margin-top: 0;
    margin-bottom: 25px;
}


.quote
{
    text-align: center;
    font-size: 25px;
    font-style: italic;
    margin-top: 20px;
}


.description
{
    text-align: center;
    font-size: 25px;
    margin: 30px;
}


.images 
{
    display: flex;
    justify-content: center;
    gap: 100px;
}

.images img 
{
    width: 50%;
    height: 300px;
    object-fit: cover;
}


footer
{
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
   position: fixed;
    width: 100%;
    bottom: 0%;
}

menu.html

<html>
    <head>
        <title>Menu</title>
         <link rel="stylesheet" href="menu.css">
    </head>
     <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <h1>Menu</h1>
    <div class="menu">
      
        <div class="menu1"><img src="biryani.jpeg" alt="biryani"><h3>Chicken Biryani</h3><p>Rs. 280</p></div>
                <div class="menu1"><img src="panner.jpeg" alt="panner"><h3>Panner Butter Masala</h3><p>Rs. 160</p></div>
                <div class="menu1"><img src="chicken.jpeg" alt="chicken"><h3>Chicken Fried Rice</h3><p>Rs. 150</p></div>
                <div class="menu1"><img src="dosa.jpeg" alt="dosa"><h3>Malasa Dosa</h3><p>Rs. 80</p></div>
                <div class="menu1"><img src="tikka.jpeg" alt="tikka"><h3>Chicken Tikka</h3><p>Rs. 220</p></div>
                <div class="menu1"><img src="veg.jpeg" alt="veg"><h3>Veg Pizza</h3><p>Rs. 200</p></div>
                <div class="menu1"><img src="ice.jpeg" alt="ice"><h3>Browine With Ice Cream</h3><p>Rs. 120</p></div>
                <div class="menu1"><img src="lime.jpeg" alt="lime"><h3>Fresh Lime Juice</h3><p>Rs. 80</p></div>
    </div>
    <footer>
        &copy;Deepalakshmi S(26014071)
    </footer>
</body>
</html>

menu.css

body 
{
    margin: 0;
    background-image: url(logo.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: whitesmoke;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right: 0%;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 20px;
    font-family: "Times New Roman";
    font-weight: bold;
}

.menu
{
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
  max-width: 1320px;
}
h1
{
  color:whitesmoke;
  font-size: 100px;
}

.menu1
{
  background: rgba(255, 248, 232, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border: 10px solid rgba(255, 255, 255, 0.75);
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.32);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.menu img
{
    
    width: 100%;
    height:150px;
}

footer 
{
    font-family: 'Times New Roman';
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}

admin.html

 <html>
    <head>
        <title>Menu</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>Administration Team</h1>
     <div class="admin">
     
     <br><br>
        <div class="admin1"><img src="p1.jpeg" alt="Deepa"><h3>Deepalakshmi S</h3><p>CEO</p></div>
        <div class="admin1"><img src="p2.jpg" alt="Vijay"><h3>Vijay</h3><p>Marketing Manager</p></div>
        <div class="admin1"><img src="p3.jpg" alt="Sam"><h3>Samantha</h3><p>Operations Manager</p></div>
        <div class="admin1"><img src="p4.jpg" alt="NP"><h3>Narendra Prasath</h3><p>HR Manager</p></div>
        <div class="admin1"><img src="p5.jpg" alt="Sai"><h3>Sai Pallavi</h3><p>Executive Chef</p></div>
        <div class="admin1"><img src="p6.jpg" alt="Dulguer"><h3>Dulquer Salmaan</h3><p>Customer Service Manager</p></div>
      </div>
    </div>
    <footer>
        &copy;Deepalakshmi S(26014071)
    </footer>

    </body>
</html>

admin.css

body 
{
    margin: 0;
    background-image: url(logo.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color: whitesmoke;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right: 0%;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color: #4b3b5c;
    text-decoration: none;
    font-size: 20px;
    font-family: "Times New Roman";
    font-weight: bold;
}
h1
{
     padding: 35px 12px 18px;
  color:whitesmoke;
  font-size: 100px;
}
.admin
{
  display: flex;
  flex-direction: row;
  gap: 24px;
  justify-content: center;
  margin: 36px auto 0;
  max-width: 1320px;
}

.admin1
{
  background: rgba(255, 248, 232, 0.96);
  color: #342319;
  width: 220px;
  padding: 12px 12px 18px;
  border: 10px solid rgba(255, 255, 255, 0.75);
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.32);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.admin img
{
    
    width: 100%;
    height:150px;
}

footer 
{
    font-family: 'Times New Roman';
    background-color: #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}

contact.html

<html>
    <head>
        <title>Contact</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

        <div class="contact">
        <br>
        <h1>CONTACT</h1>
        <h2>Visit us at:</h2>
        <p>Maybell<br>132,Anna Nagar<br>Chennai<br>India</p>
        <h2>Phone:</h2>
        <p>+91 9677972889</p>
        <h2>Email ID:</h2>
        <p>maybell@gmail.com</p>
        </div>

    <footer>
        &copy;Deepalakshmi S(26014071)
    </footer>

    </body>
</html>

contact.css

body
{
    margin: 0;
    background-image: url("logo.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family: Arial;
    color: whitesmoke;
}

header
{
    background-color:whitesmoke;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right: 0%;

    display: flex;
    justify-content: space-around;
}
header a
{
    color:black ;
    font-family: "Times New Roman";
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}

.contact
{
  text-align: center;
  margin: auto;
  padding: 30px 38px;
  border-radius: 20px;
 
}
h1 
{
  text-align: center;
  color:bisque;
  font-size: 25px;
}


.contact h2
{
  text-align: center;
  color: blanchedalmond;
  font-size: 25px;
  margin: 25px 0 15px;
}

.contact p
{
  text-align: center;
  font-size: 25px;
  line-height: 1.70;
}

footer
{
    background-color:  #605c5a;
    color: #f8f6f6;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
    

}

```

## OUTPUT:
<img width="833" height="427" alt="image" src="https://github.com/user-attachments/assets/25a3e7b6-c636-42b7-b6fa-5a11a4c117b9" />
<img width="827" height="412" alt="image" src="https://github.com/user-attachments/assets/cbbc2fce-e7c7-410d-9318-63f7bdd7a0c8" />
<img width="813" height="412" alt="image" src="https://github.com/user-attachments/assets/d8b93d4a-2a96-45df-acc2-b5f041f1a413" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.


