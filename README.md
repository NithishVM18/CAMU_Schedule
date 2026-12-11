# Ex08 CAMU Schedule using Bootstrap
## Date:11-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>

<head>
  <title> sample web page</title>
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>
 <center><h3><i>SLOT TIME TABLE - NITHISH V M</i> ( 26018775 )</h3>
 <table class="table">
    
    <tr class="bg-primary">
         <td >Day/Time</td>
         <td>Monday</td>
         <td>Tuesday</td>
         <td>Wednesday</td>
         <td>Thursday</td>
         <td>Friday</td>
         <td>Saturday</td>

     </tr>
     <tr class="bg-success">
          <td >8:00-10:00</td>
          <td>English</td>
          <td>Python</td>
          <td>english</td>
          <td>Digital Electronics</td>
          <td>Maths</td>
          <td>Web Application</td>


       </tr>
     <tr class="bg-info">
          <td>10:00-12:00</td>
          <td>Digital Electronics</td>
          <td>career development</td>
          <td>Free Slot</td>
          <td>Maths</td>
          <td>Free Slot</td>
          <td>Free Slot</td>
          
     </tr>
     <tr class="bg-danger">
          <td >12:00-1:00</td>
           <td  colspan="6" align="center" >Lunch Break</td>
          
      

      </tr> 
      <tr calss="bg-white">  
          <td >1:00-3:00</td>
          <td>Free Slot</td>
          <td>Free Slot</td>
          <td>Python</td>
          <td>Free Slot</td>
          <td>Web Application</td>
          <td>Web Application</td>


       </tr>
       <tr class="bg-warning">
           <td >3:00-5:00</td>
           <td>Python</td>
           <td>Free Slot</td>
           <td>Free Slot</td>
           <td>Free Slot</td>
           <td>Free Slot</td>
           <td>Free Slot</td>

       </tr>

          </table>

              
          </center>      
     </body> 
</html>

```

## OUTPUT:

![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
